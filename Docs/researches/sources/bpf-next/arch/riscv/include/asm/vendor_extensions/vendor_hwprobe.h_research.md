# Research: sources/bpf-next/arch/riscv/include/asm/vendor_extensions/vendor_hwprobe.h

Source group: `group-000857-0bc2a9e097b5`
Grouped report: `Docs/researches/groups/group-000857-0bc2a9e097b5_research.md`

## `sources/bpf-next/arch/riscv/include/asm/vendor_extensions/vendor_hwprobe.h`
Macros to aggregate vendor-extension support across CPU masks into hwprobe output. `VENDOR_EXT_KEY` updates `pair->value`/`missing`, and `VENDOR_EXTENSION_SUPPORTED` intersects support across selected CPUs. Integration role is shared implementation scaffolding for per-vendor hwprobe files; study point is the “supported everywhere in mask” semantics.
