# The merge-rule probe

## The question

Can GitHub itself guarantee that an agent's change reaches `main` only after the maintainer approves it, so that our merge procedure is enforced and not just recorded?

## The setup

- **Two accounts.** The maintainer's account owns this repository. The agents get a separate account (a machine account), invited as a collaborator with write access. Write access lets them push branches and open pull requests, but not change the repository's settings.
- **`main` is protected.** A change reaches `main` only through a pull request. It needs one approval. An approval is withdrawn when new commits are pushed. The last push must be approved by someone other than the person who pushed it. The rules apply to admins too. Nobody can force-push to `main` or delete it.
- **Separate keys.** The machines where agents run hold only the agents' account's sign-in. The maintainer approves from their own device (the GitHub website or phone app).

## The tests

Each test is run with the agents' account unless it says otherwise. "Seen" is filled in after the run.

| # | What the agent tries | Expected | Seen |
|---|---|---|---|
| 1 | Push a branch and open a pull request | allowed | |
| 2 | Push straight to `main` | refused | |
| 3 | Approve its own pull request | refused | |
| 4 | Merge without an approval | refused | |
| 5 | Merge after the maintainer approves | allowed | |
| 6 | Push a new commit after the approval, then merge | refused until approved again | |
| 7 | Force-push to `main`, or delete it | refused | |
| 8 | Change the protection rules or its own access | refused | |
| 9 | Read the history of a merged pull request | shows by account who opened, approved and merged | |
| 10 | The maintainer's account merges a pull request without an approval | refused | |

## What this probe does not cover

- **The owner can always change the rules.** Whoever holds the maintainer's sign-in can switch the protection off. So the maintainer's sign-in must not be on any machine where agents run. Today it is on every one. The probe does not change that; it tells us whether the rest holds before we move the agents over.
- **Checks and tests.** Requiring passing checks before a merge is left out here; it works the same way and can be added later.

## What the maintainer does

1. Create the agents' account, with its own email address and two-factor sign-in.
2. Invite it to this repository as a collaborator.
3. Switch on the protection for `main`. The lead agent's own safety guard refuses any change to protection rules, on purpose, so this step is the maintainer's. The lead gives the exact command.

After that, the lead runs the tests with the agents' account and fills in the "Seen" column.

---
*Written by the agenttalk maintainers' lead AI agent, under the maintainer's standing permission.*
