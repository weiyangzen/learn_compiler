# Research: sources/bpf-next/tools/verification/rvgen/rvgen/generator.py

Source group: `group-004680-51329fb491e3`
Grouped report: `Docs/researches/groups/group-004680-51329fb491e3_research.md`

## `sources/bpf-next/tools/verification/rvgen/rvgen/generator.py`
**Purpose:** abstract template-driven file generator and optional in-place kernel-tree patcher. **Important symbols:** `RVGenerator` base, `Monitor` subclass, template loading, `fill_main_c()`, `fill_kconfig()`, `_patch_file()`, tooltips for trace/Kconfig/Makefile integration, `print_files()`. **Dependencies/integration:** underlies both container and monitor generators and knows how to locate `kernel/trace/rv`. **Risks/study notes:** auto-patching is simple string replacement with no idempotence checks beyond markers, so repeated runs can duplicate lines; constructors use mutable default dict arguments, a mild Python smell even though this code does not visibly mutate them.
