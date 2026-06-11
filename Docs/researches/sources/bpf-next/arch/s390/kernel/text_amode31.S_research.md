# Research: sources/bpf-next/arch/s390/kernel/text_amode31.S

Source group: `group-000870-29e81e8cca0e`
Grouped report: `Docs/researches/groups/group-000870-29e81e8cca0e_research.md`

## `sources/bpf-next/arch/s390/kernel/text_amode31.S`
- Holds helper code/data that must remain below 2 GiB so 31-bit addressing mode instructions and low-address firmware interactions remain valid after relocation.
- Provides AMODE31 wrappers for DIAG instructions (`_diag14_amode31`, `_diag210_amode31`, `_diag8c_amode31`, `_diag26c_amode31`, `_diag0c_amode31`) with `sam31`/`sam64` transitions and AMODE31 exception tables.
- `_diag308_reset_amode31` is the most involved path: saves control regs/FPC/prefix/PSW, sets restart PSW at absolute 0, issues DIAG 308 reset, switches back to ESAME, restores state, and resumes.
- `BR_EX_AMODE31_r14` is a local return thunk because normal expoline thunks might be unreachable from below-2G text.
- Integration role: linked into `.amode31.*` regions described in `vmlinux.lds.S`; used by code needing 31-bit-safe firmware calls.
- Risks/study notes: highly ABI/hardware-sensitive assembly; relocation, prefix, and mode-switch details must match linker placement and exception-table format exactly.
