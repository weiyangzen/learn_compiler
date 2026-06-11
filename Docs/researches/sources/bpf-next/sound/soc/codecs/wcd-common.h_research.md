# Research: sources/bpf-next/sound/soc/codecs/wcd-common.h

Source group: `group-004327-427e5031a723`
Grouped report: `Docs/researches/groups/group-004327-427e5031a723_research.md`

## `sources/bpf-next/sound/soc/codecs/wcd-common.h`
Purpose: header for shared WCD helpers and small common data structures.

Important symbols/configuration:
- `WCD_MAX_MICBIAS` fixes storage size at 4.
- `struct wcd_sdw_ch_info` plus `WCD_SDW_CH()` macro describe SoundWire port/channel mappings.
- `struct wcd_common` stores device pointer, number of configured biases, and parsed micbias values both in mV and register units.
- Declares `wcd_sdw_component_ops` and the helper functions exported from `wcd-common.c`.

Dependencies/integration:
- Forward-declares `device`, `sdw_slave`, `sdw_bus_params`, `irq_domain`, and `sdw_slave_status` to keep the header light.
- Used by codec-specific drivers that want shared DT and SoundWire behavior.

Risks:
- `max_bias` is runtime-controlled while backing arrays are fixed-size 4; callers must bound it correctly.
- No per-field documentation for channel masks or bus params behavior beyond names.

Study notes:
- This is a narrow utility header, not a hardware description.
- `micb_mv` vs `micb_vout` separation matters: one is physical voltage, one is encoded register value.
