# Research: sources/bpf-next/include/xen/interface/platform.h

Source group: `group-003892-3358877d4ab9`
Grouped report: `Docs/researches/groups/group-003892-3358877d4ab9_research.md`

## `sources/bpf-next/include/xen/interface/platform.h`
- Purpose: dom0-oriented platform hypercall ABI covering clock setting, memory types, microcode, EFI runtime, firmware info, ACPI sleep, CPU frequency, CPU hotplug, PM info, and symbol lookup.
- Important symbols: `XENPF_INTERFACE_VERSION`, `XENPF_*` command numbers, `struct xen_platform_op` tagged union, EFI subcommand constants `XEN_EFI_*`, and data structs such as `xenpf_firmware_info`, `xenpf_getidletime`, `xenpf_set_processor_pminfo`.
- Dependencies/integration: includes `xen/interface/xen.h`; consumers populate `xen_platform_op.cmd` plus `interface_version`.
- Risks: union-heavy ABI with many architecture- and firmware-specific branches; wrong `cmd`/union pairing will misinterpret memory. Several fields are marked MBZ or have direction-specific semantics.
- Study notes: treat this as a syscall multiplexor spec; the final `pad[128]` shows the union must remain large and stable.
