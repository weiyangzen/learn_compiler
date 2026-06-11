# Research: sources/bcc/scripts/c-style-check.sh

Source group: `group-000071-c071ea93fe0d`
Grouped report: `Docs/researches/groups/group-000071-c071ea93fe0d_research.md`

## `sources/bcc/scripts/c-style-check.sh`
Style gate for changed C/C++ files. It prepends `scripts/` to `PATH` so `git clang-format` can be found there, checks for `clang-format`, then runs `git clang-format $GITREF --diff --extensions h,c,cc` against `origin/master` by default and fails if any diff lines are produced. Integration role is lightweight pre-submit/CI formatting enforcement. Risk: only checks changed files relative to a ref, so formatting drift outside that diff is ignored.
