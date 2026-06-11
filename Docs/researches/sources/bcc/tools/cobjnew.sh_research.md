# Research: sources/bcc/tools/cobjnew.sh

Source group: `group-000079-ccdddd6e3371`
Grouped report: `Docs/researches/groups/group-000079-ccdddd6e3371_research.md`

## `sources/bcc/tools/cobjnew.sh`
Purpose: tiny shell wrapper delegating to `lib/uobjnew.py -l c`.
Important symbols/config: computes `lib=$(dirname $0)/lib` and forwards all args unchanged.
Dependencies/integration: assumes sibling `lib/uobjnew.py` exists and is executable/interpretable; integration role is CLI convenience for generating C-oriented uprobe skeletons.
Risks/study notes: no quoting around `$(dirname $0)` or `$lib`, so paths with spaces are fragile; behavior is entirely determined by the downstream Python tool, which is not shown here.
