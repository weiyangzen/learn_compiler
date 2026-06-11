# Research: sources/bpf-next/drivers/gpu/nova-core/gpu.rs

Source group: `group-001849-1ba715252792`
Grouped report: `Docs/researches/groups/group-001849-1ba715252792_research.md`

## `sources/bpf-next/drivers/gpu/nova-core/gpu.rs`
- Purpose: core GPU object and chipset/spec identification; orchestrates early boot sequencing and long-lived runtime resources.
- Important symbols: `Chipset`, `Architecture`, `Revision`, `Spec`, `Gpu`; helper macro `define_chipset!`; `Chipset::needs_fwsec_bootloader`.
- Dependencies: BAR0 MMIO, GFW wait, `SysmemFlush`, generic `Falcon<GspFalcon>` and `Falcon<Sec2Falcon>`, `Gsp` runtime object.
- Integration role: central runtime aggregate created during PCI probe; it identifies hardware, waits for baseline firmware, registers sysmem flush, instantiates Falcons, creates GSP runtime state, and triggers `gsp.boot`.
- Risks: probe path is tightly coupled and failure-prone because multiple firmware/MMIO subsystems must succeed in order. `unbind` only unregisters sysmem flush; broader shutdown is not visible in this subset.
- Study notes: `Spec::new` intentionally uses `BOOT_0` only as an era filter and `BOOT_42` for precise chipset/revision on supported parts.
