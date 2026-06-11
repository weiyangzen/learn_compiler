# Research: sources/bpf-next/drivers/gpu/nova-core/gfw.rs

Source group: `group-001849-1ba715252792`
Grouped report: `Docs/researches/groups/group-001849-1ba715252792_research.md`

## `sources/bpf-next/drivers/gpu/nova-core/gfw.rs`
- Purpose: waits for early GPU firmware/devinit completion before driver initialization proceeds.
- Important symbols: `wait_gfw_boot_completion`.
- Dependencies: BAR0 scratch registers and polling utilities.
- Integration role: very early readiness gate in `Gpu::new`; prevents touching the GPU before secure firmware has lowered privilege and signaled boot completion.
- Risks: fixed 4-second timeout; if hardware/firmware is slow or wedged, the whole probe path fails early.
- Study notes: the privilege-mask check before reading `GFW_BOOT` is a subtle but important access-control requirement.
