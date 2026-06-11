# Research: sources/bpf-next/drivers/mmc/host/wbsd.h

Source group: `group-002328-ca76f3eb83f1`
Grouped report: `Docs/researches/groups/group-002328-ca76f3eb83f1_research.md`

## `sources/bpf-next/drivers/mmc/host/wbsd.h`
- Purpose: shared register definitions, bit masks, constants, and `struct wbsd_host` layout for the Winbond driver.
- Important symbols/configuration: it defines Super-I/O config registers (`WBSD_CONF_*`), runtime I/O registers (`WBSD_CMDR`, `WBSD_DFR`, `WBSD_CSR`, etc.), indexed internal registers (`WBSD_IDX_*`), interrupt/status bits, DMA/FIFO control bits, response formats, and `WBSD_DMA_SIZE = 65536`.
- Integration role: `wbsd.c` depends on this header for all hardware addressing and for the driver-private host structure containing MMC state, SG/DMA bookkeeping, work items, and the detection timer.
- ABI/binary-tooling relevance: the numeric constants here are the hardware ABI for both the runtime I/O window and Super-I/O config mode; mistakes here would corrupt chip configuration or transfer sequencing.
- Risks/study notes: comments expose historical assumptions, for example `lock` is described as a “Mutex” even though the field is actually a `spinlock_t`. The header does not encode the hardware errata directly, so the behavioral caveats live in `wbsd.c`; read both together.
