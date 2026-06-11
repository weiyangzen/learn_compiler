# Research: sources/bpf-next/arch/s390/kernel/vmlinux.lds.S

Source group: `group-000870-29e81e8cca0e`
Grouped report: `Docs/researches/groups/group-000870-29e81e8cca0e_research.md`

## `sources/bpf-next/arch/s390/kernel/vmlinux.lds.S`
- Main s390 kernel linker script controlling section layout, bootdata preservation, AMODE31 placement, alternative tables, stack protector tables, and final image metadata.
- Defines separate text/data PT_LOADs, custom handling for `.data..ro_after_init`, `.amode31.*`, `.stack_prot_table`, `.nospec_*`, and emits `.vmlinux.info` used by the decompressor.
- Explicitly asserts `.got.plt`, `.plt`, and `.rela.*` are empty or reserved-only, which enforces no runtime PLT/RELA in the kernel image.
- Includes boot-data preservation macros, per-CPU layout, init/freeable sections, and KASAN/stackprotector conditional metadata.
- Integration role: fundamental build artifact tying together many files in this manifest, especially stack protector patching and AMODE31 helpers.
- Risks/study notes: linker-defined symbols are consumed directly by runtime code; layout changes can silently break boot, decompressor patching, or crash tooling.
