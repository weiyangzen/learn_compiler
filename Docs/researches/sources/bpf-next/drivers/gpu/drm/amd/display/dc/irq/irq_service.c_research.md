# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/irq_service.c

Source group: `group-001433-b0921a9a6665`
Grouped report: `Docs/researches/groups/group-001433-b0921a9a6665_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/irq_service.c`
- Purpose: generic IRQ service implementation shared by all generation-specific backends.
- Important symbols: `dal_irq_service_construct/destroy/set/ack/to_irq_source`, `dal_irq_service_set_generic`, `dal_irq_service_ack_generic`, `hpd0_ack`, `hpd1_ack`, `find_irq_source_info`.
- Dependencies: `dm_read_reg/dm_write_reg`, logging macros, `reg_helper.h` field helpers, `irq_service_interface.h`, and generation-specific headers included for build composition.
- Integration role: all per-generation services only supply `irq_service->info` and `irq_service->funcs`; this file performs actual enable/ack MMIO writes and special HPD polarity toggling based on sensed pin state.
- Risks/study notes: dummy handlers intentionally warn and assert when used; `find_irq_source_info` trusts table shape and enum alignment; HPD ACK behavior is stateful because it flips interrupt polarity after each acknowledge.
