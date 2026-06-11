# Research: sources/bpf-next/drivers/mmc/host/cb710-mmc.h

Source group: `group-002316-5aae1656cb99`
Grouped report: `Docs/researches/groups/group-002316-5aae1656cb99_research.md`

## `sources/bpf-next/drivers/mmc/host/cb710-mmc.h`
- Purpose: local header defining CB710 MMC per-reader state, helper conversions between slot and `mmc_host`, and the visible register/bitfield map for the CB710 MMC function.
- Important symbols/config: `struct cb710_mmc_reader` stores in-flight request, IRQ lock, last power mode, and finish BH work. Register macros cover config, IRQ enable, status, command/response, and transfer-size ports; status bits expose card-detect/write-protect and FIFO/busy/event conditions.
- Dependencies: `linux/cb710.h` for slot/chip/platform abstractions and `linux/workqueue.h` for deferred completion.
- Integration role: this header underpins `cb710-mmc.c`; all low-level port accesses and command encoding rely on these offsets and masks.
- Risks/study notes: the comment “this might be all wrong ;)” is a direct warning that the register map is partially inferred. `CB710_MMC_IE_TEST_MASK` and command/response encoding bits are especially worth validating against hardware traces if behavior diverges.
