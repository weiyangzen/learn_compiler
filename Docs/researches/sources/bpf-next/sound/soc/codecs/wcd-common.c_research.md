# Research: sources/bpf-next/sound/soc/codecs/wcd-common.c

Source group: `group-004327-427e5031a723`
Grouped report: `Docs/researches/groups/group-004327-427e5031a723_research.md`

## `sources/bpf-next/sound/soc/codecs/wcd-common.c`
Purpose: shared Qualcomm WCD helper code for micbias DT parsing and SoundWire component/runtime glue.

Important symbols/configuration:
- Micbias limits are hardcoded: 1000–2850 mV, default 1800 mV.
- `wcd_get_micb_vout_ctl_val()` converts millivolts to a 50 mV step register value.
- `wcd_dt_parse_micbias_info()` fills `struct wcd_common` arrays using DT properties `qcom,micbias%d-microvolt`.
- `wcd_sdw_component_ops` enables runtime PM with autosuspend on bind and tears it down on unbind.
- `wcd_update_status()` flushes regcache when a SoundWire slave becomes attached.
- `wcd_bus_config()` writes host clock divide-by-2 for the next bank.
- `wcd_interrupt_callback()` repeatedly dispatches nested IRQ 0 until three status registers read as zero.

Dependencies/integration:
- Depends on OF, SoundWire, regmap, runtime PM, and Linux component framework.
- Intended as reusable glue for multiple codec drivers, not a standalone device driver.

Risks:
- `wcd_get_micbias_val()` logs an “unsupported voltage” using the converted return code variable after overwrite; the message can be misleading.
- `sprintf()` into a fixed 64-byte buffer is probably safe here but still old-style.
- `wcd_bus_config()` ignores `sdw_write()` failures.
- `wcd_interrupt_callback()` assumes status bits clear via nested handling; if not, looping could persist.

Study notes:
- The micbias helpers normalize DT into register-programmable units.
- The SoundWire helpers are intentionally thin wrappers around framework behavior.
