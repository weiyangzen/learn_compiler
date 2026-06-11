# Research: sources/bpf-next/tools/verification/rvgen/__main__.py

Source group: `group-004680-51329fb491e3`
Grouped report: `Docs/researches/groups/group-004680-51329fb491e3_research.md`

## `sources/bpf-next/tools/verification/rvgen/__main__.py`
**Purpose:** CLI entrypoint for generating RV monitors or containers from DOT/LTL specs. **Important symbols:** argparse setup with global `--description`/`--auto_patch`, subcommands `monitor` and `container`, dispatch to `da2k`, `ha2k`, `ltl2k`, or `Container`, final checklist printing. **Dependencies/integration:** imports generator classes from the `rvgen` package and can patch a kernel tree in place. **Risks/study notes:** `--auto_patch` is intentionally mutating; input validation is mostly delegated to downstream generators and exceptions.
