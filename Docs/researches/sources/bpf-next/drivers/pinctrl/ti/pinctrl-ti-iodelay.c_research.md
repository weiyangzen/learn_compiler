# Research: sources/bpf-next/drivers/pinctrl/ti/pinctrl-ti-iodelay.c

Source group: `group-003067-d6104c02186e`
Grouped report: `Docs/researches/groups/group-003067-d6104c02186e_research.md`

## `sources/bpf-next/drivers/pinctrl/ti/pinctrl-ti-iodelay.c`
- Purpose: Pin configuration driver for TI’s IODelay hardware block, aimed at DRA7. It converts DT `pinctrl-pin-array` data into per-pin delay programming and exposes it through the generic pinctrl/pinconf framework.
- Important symbols: `struct ti_iodelay_reg_data`, `ti_iodelay_reg_values`, `ti_iodelay_cfg`, `ti_iodelay_pingroup`, `ti_iodelay_device`; helpers `ti_iodelay_extract()`, `ti_iodelay_compute_dpe()`, `ti_iodelay_pinconf_set()`, `ti_iodelay_pinconf_init_dev()`, `ti_iodelay_dt_node_to_map()`, `ti_iodelay_alloc_pins()`; SoC data `dra7_iodelay_data`; match table `ti_iodelay_of_match`.
- Configuration model: Probe reads bootloader-initialized calibration registers, computes coarse/fine delay parameter equations (`cdpe`/`fdpe`), unlocks the global block, and later programs individual pin registers from DT-provided `<offset agnostic-delay gnostic-delay>` tuples. Groups are synthetic DT nodes, and the only accepted pinconf value is a dummy `PIN_CONFIG_END`.
- Dependencies: Linux regmap/MMIO, OF, property parsing, generic pinctrl core helpers from `../core.h` and `../devicetree.h`, and DRA7-specific register layout in `dra7_iodelay_data`.
- Integration role: Registers as `DRIVER_NAME = "ti-iodelay"` via `module_platform_driver`. It is not a mux driver; it registers only pinctrl and pinconf ops, then enables the pinctrl device so client nodes can apply delay groups from DT.
- Risks: Hardware programming is sensitive. Delay calculations truncate integer divisions intentionally, and coarse/fine overflow is only masked with warnings. The driver deliberately leaves per-pin values unlocked after programming to accommodate runtime use cases like MMC mode changes, which trades safety for flexibility. `ti_iodelay_alloc_pins()` computes pin count from `max_register` and register geometry; off-by-one assumptions here would corrupt pin indexing. Group configuration rejects anything except a single `PIN_CONFIG_END`, so misuse from non-DT callers is easy.
- Study notes: The critical flow is `probe` -> `pinconf_init_dev` -> calibration read/derive -> `dt_node_to_map` building generic groups -> `pinconf_group_set` replaying each `ti_iodelay_cfg`. Debugfs support is useful because it prints live register triplets and the stored agnostic/gnostic delays.
