# Research: sources/bpf-next/drivers/gpio/gpio-tpic2810.c

Source group: `group-001314-43bc9a23caec`
Grouped report: `Docs/researches/groups/group-001314-43bc9a23caec_research.md`

## `sources/bpf-next/drivers/gpio/gpio-tpic2810.c`
- Purpose: GPIO facade over the TI TPIC2810 I2C LED/output driver.
- Important symbols/config: `struct tpic2810`, single cached `buffer`, write command `TPIC2810_WS_COMMAND`, output-only template chip with `set_multiple`.
- Dependencies/integration: pure I2C SMBus byte-data writes, OF and I2C ID matching, mutex protects read-modify-write of the cached byte.
- Risks/study notes: `set()` and `set_multiple()` always return success even if the SMBus write fails, because `tpic2810_set_mask_bits()` swallows the error.
