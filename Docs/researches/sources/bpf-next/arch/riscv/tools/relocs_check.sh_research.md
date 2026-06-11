# Research: sources/bpf-next/arch/riscv/tools/relocs_check.sh

Source group: `group-000862-b2ed0ad70b80`
Grouped report: `Docs/researches/groups/group-000862-b2ed0ad70b80_research.md`

## `sources/bpf-next/arch/riscv/tools/relocs_check.sh`
- Purpose: architecture wrapper around the generic relocation checker for RISC-V `vmlinux`.
- Important symbols/config: requires `objdump`, `nm`, and `vmlinux` args; filters generic output to tolerate only `R_RISCV_RELATIVE` and `R_RISCV_NONE`; warns with a line count otherwise.
- Dependencies: shell, generic `scripts/relocs_check.sh`, and toolchain relocation naming.
- Integration/risk/study notes: the accepted-relocation allowlist is the whole point; any new legitimate relocation type needs updating here or builds will warn.
