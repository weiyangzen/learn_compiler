# Research: sources/bpf-next/tools/perf/arch/s390/entry/syscalls/syscall.tbl

Source group: `group-004436-a5756e85652b`
Grouped report: `Docs/researches/groups/group-004436-a5756e85652b_research.md`

## `sources/bpf-next/tools/perf/arch/s390/entry/syscalls/syscall.tbl`
**Purpose:** s390 syscall ABI table. **Key symbols/config:** simple `<nr> <abi> <syscall> <entry>` format with `common` ABI only; tracks legacy, modern, and arch-specific syscalls such as `s390_runtime_instr`, `s390_pci_mmio_*`, `s390_guarded_storage`. **Dependencies/integration:** build-time syscall-number source and ABI documentation input. **Risks/study notes:** stable numbering is the contract; unlike mixed-ABI tables, complexity is mostly in reserved holes and s390-only entries.
