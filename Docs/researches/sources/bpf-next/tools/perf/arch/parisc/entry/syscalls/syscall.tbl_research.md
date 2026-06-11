# Research: sources/bpf-next/tools/perf/arch/parisc/entry/syscalls/syscall.tbl

Source group: `group-004436-a5756e85652b`
Grouped report: `Docs/researches/groups/group-004436-a5756e85652b_research.md`

## `sources/bpf-next/tools/perf/arch/parisc/entry/syscalls/syscall.tbl`
**Purpose:** PA-RISC syscall ABI table covering common, 32-bit, and 64-bit variants. **Key symbols/config:** five-column format allows compat entrypoints; many entries split time32/time64 behavior and arch wrappers such as `sys_clone_wrapper`, `parisc_*`, and `compat_sys_*`. **Dependencies/integration:** syscall-number source for build/ABI tooling. **Risks/study notes:** exact numbering plus compat dispatch are the main contracts; many “was ...” gaps and dual-width rows make accidental renumbering particularly dangerous.
