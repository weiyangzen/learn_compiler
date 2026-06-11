# Research: sources/bpf-next/arch/riscv/kernel/vendor_extensions/mips_hwprobe.c

Source group: `group-000859-f6eed79f3421`
Grouped report: `Docs/researches/groups/group-000859-f6eed79f3421_research.md`

## `sources/bpf-next/arch/riscv/kernel/vendor_extensions/mips_hwprobe.c`
Implements hwprobe exposure for MIPS vendor extensions. `hwprobe_isa_vendor_ext_mips_0()` uses the common `VENDOR_EXTENSION_SUPPORTED` macro and the per-hart bitmap list to fill a `RISCV_HWPROBE_KEY_VENDOR_EXT_MIPS_0` style response.

Integration role is the vendor-specific hook called from `sys_hwprobe.c`.
