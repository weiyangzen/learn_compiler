# Research: sources/bpf-next/drivers/gpu/drm/panthor/panthor_fw.c

Source group: `group-001768-53872ce190d6`
Grouped report: `Docs/researches/groups/group-001768-53872ce190d6_research.md`

## `sources/bpf-next/drivers/gpu/drm/panthor/panthor_fw.c`
- Purpose: firmware loader, shared-interface parser, MCU boot/reset/watchdog control, and FW IRQ handling for CSF GPUs.
- Important symbols: firmware binary parsing structs and helpers (`panthor_fw_binary_iter*`, section/build-info loaders); `struct panthor_fw` holds MCU VM, loaded sections, shared interface pointers, watchdog work, waitqueue, boot flag, and IRQ state; `panthor_fw_load()` validates header/version and loads interface sections into kernel BOs mapped into the FW VM; `panthor_fw_start/stop/pre_reset/post_reset` control MCU lifecycle and fast-vs-slow reset behavior; `panthor_fw_wait_acks()` underpins global/CSG request acknowledgement waits.
- Dependencies/integration: depends on GPU register access, VM/GEM mapping, scheduler event reporting, runtime reset flow, doorbells/register definitions, and FW interface layouts from `panthor_fw.h`.
- Risks/study notes: parser is defensive about alignment, bounds, and unsupported flags, but optional/ignored entry types mean some firmware metadata is intentionally skipped; shared sections are CPU-mapped and partially uncached/write-combined, which is why interface req updates use spinlock-protected plain stores instead of atomic cmpxchg; watchdog ping failure escalates to device reset.
