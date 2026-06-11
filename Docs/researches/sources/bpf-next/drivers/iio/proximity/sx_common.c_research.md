# Research: sources/bpf-next/drivers/iio/proximity/sx_common.c

Source group: `group-001962-83f562f2aaad`
Grouped report: `Docs/researches/groups/group-001962-83f562f2aaad_research.md`

## `sources/bpf-next/drivers/iio/proximity/sx_common.c`
- Purpose: reusable Semtech SAR sensor support layer implementing shared IRQ, buffered capture, event handling, channel enable tracking, device init, and common probe flow.
- Important symbols/config: exported `sx_common_events[3]`; IRQ bit definitions assume a common Semtech layout; `sx_common_update_chan_en()` centralizes read/event channel masking; `sx_common_probe()` handles regulators, WHOAMI check, trigger/buffer setup, and IIO registration through chip-specific callbacks.
- Dependencies/integration: depends on `sx_common_chip_info`/`sx_common_ops` from the header, `regmap`, regulators, threaded IRQs, IIO triggers, and chip-specific `ops` such as `read_prox_data`, `wait_for_sample`, `init_compensation`, and `get_default_reg`.
- Risks/study notes: this file assumes IRQ bit ordering is uniform across supported chips; completion reinit happens only in the IRQ path of `sx_common_read_proximity()`, while polled mode uses the chip callback; event IRQ masking is shared across channels and only toggled on first/last event user, so channel bookkeeping correctness is critical.
