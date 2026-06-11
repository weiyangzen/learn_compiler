# Research: sources/bpf-next/arch/riscv/kernel/vendor_extensions/sifive_hwprobe.c

Source group: `group-000859-f6eed79f3421`
Grouped report: `Docs/researches/groups/group-000859-f6eed79f3421_research.md`

## `sources/bpf-next/arch/riscv/kernel/vendor_extensions/sifive_hwprobe.c`
Hwprobe exposure for SiFive vendor extensions. `hwprobe_isa_vendor_ext_sifive_0()` checks the per-hart vendor bitmap and sets corresponding UAPI bits through `VENDOR_EXT_KEY(...)`.

Integration role is a vendor-specific extension-reporting hook. Risk is ABI mapping correctness between internal bit numbers and UAPI flags.
