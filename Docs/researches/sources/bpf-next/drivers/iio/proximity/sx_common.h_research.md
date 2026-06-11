# Research: sources/bpf-next/drivers/iio/proximity/sx_common.h

Source group: `group-001962-83f562f2aaad`
Grouped report: `Docs/researches/groups/group-001962-83f562f2aaad_research.md`

## `sources/bpf-next/drivers/iio/proximity/sx_common.h`
- Purpose: interface contract for Semtech common SAR support.
- Important symbols/config: `SX_COMMON_REG_IRQ_SRC`, `SX_COMMON_MAX_NUM_CHANNELS`, `sx_common_reg_default`, callback table `sx_common_ops`, chip descriptor `sx_common_chip_info`, and runtime state `sx_common_data`.
- Dependencies/integration: imported by per-chip drivers that want to reuse `sx_common_probe()` and the exported event/read helpers; the header fixes buffer layout and expects chip-specific `iio_channels`/`iio_info`.
- Risks/study notes: `static_assert(SX_COMMON_MAX_NUM_CHANNELS < BITS_PER_LONG)` makes channel bitfields safe in `unsigned long`; `sx_common_data.buffer` is ABI-relevant for triggered buffer layout and timestamp alignment; suspend support is hinted by `suspend_ctrl` but not implemented in this file.
