# Research: sources/bpf-next/drivers/iio/pressure/hsc030pa.h

Source group: `group-001959-8afc646a1403`
Grouped report: `Docs/researches/groups/group-001959-8afc646a1403_research.md`

## `sources/bpf-next/drivers/iio/pressure/hsc030pa.h`
Purpose: shared internal ABI for HSC transport wrappers and core logic. Important symbols/config: fixed packet size `HSC_REG_MEASUREMENT_RD_SIZE`, `struct hsc_data` with computed scaling and DMA-aligned buffer, `hsc_recv_fn` callback type, `struct hsc_chip_data`, and the `enum hsc_func_id` transfer-function identifiers. Integration role: lets bus-specific drivers plug a simple receive routine into `hsc_common_probe()` while reusing channel layout and scaling logic. Risks/study notes: the API assumes the wire format is exactly 4 bytes and that transport code fills `buffer` in sensor-native order, so any bus wrapper bug will directly corrupt both direct and buffered paths.
