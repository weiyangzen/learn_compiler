# Research: sources/bpf-next/arch/riscv/kernel/vendor_extensions.c

Source group: `group-000859-f6eed79f3421`
Grouped report: `Docs/researches/groups/group-000859-f6eed79f3421_research.md`

## `sources/bpf-next/arch/riscv/kernel/vendor_extensions.c`
Central registry and query helper for vendor ISA extensions. It builds `riscv_isa_vendor_ext_list[]` from enabled vendor submodules and implements `__riscv_isa_vendor_extension_available()` for either all-harts or per-CPU checks.

Integration role is shared capability infrastructure used by hwprobe and cpufeature consumers. Risk is low, but the switch statement must stay synchronized with enabled vendor modules and vendor IDs.
