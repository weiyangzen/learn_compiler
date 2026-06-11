# Research: sources/bpf-next/drivers/misc/lattice-ecp3-config.c

Source group: `group-002305-c381ad6b654a`
Grouped report: `Docs/researches/groups/group-002305-c381ad6b654a_research.md`

## `sources/bpf-next/drivers/misc/lattice-ecp3-config.c`
- Purpose: SPI FPGA configuration loader for Lattice ECP3 devices using a firmware blob (`lattice-ecp3.bit`).
- Important symbols:
  - Firmware async callback: `firmware_load()`.
  - FPGA command/status constants: `FPGA_CMD_*`, `FPGA_STATUS_*`, supported JEDEC IDs.
  - Probe/remove: `lattice_ecp3_probe()` requests firmware asynchronously; `remove()` waits for completion.
- Dependencies/integration:
  - SPI transport plus Linux firmware loader (`request_firmware_nowait()`).
  - Matches SPI IDs `ecp3-17` and `ecp3-35`.
- Risks:
  - Async firmware path performs many SPI operations without checking every return value; error propagation is inconsistent.
  - `release_firmware(fw)` is only called on the success path after size validation; early exits before that leak the firmware reference.
  - Configuration logic allocates a full `fw->size + 8` buffer, so large bitstreams depend on contiguous allocation.
- Study notes:
  - Sequence is: read ID/status, `REFRESH`, `WRITE_EN`, `CLEAR`, poll for cleared state, stream bitstream with `WRITE_INC`, `WRITE_DIS`, then re-read status.
  - Status/JEDEC are handled as big-endian 32-bit values.
