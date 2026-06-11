# Research: sources/bpf-next/drivers/media/rc/iguanair.c

Source group: `group-002229-86663a9ba239`
Grouped report: `Docs/researches/groups/group-002229-86663a9ba239_research.md`

## `sources/bpf-next/drivers/media/rc/iguanair.c`
- Purpose: USB IR transceiver driver for IguanaWorks devices with both RX and TX support.
- Important symbols: command set (`CMD_GET_VERSION`, `CMD_GET_BUFSIZE`, `CMD_GET_FEATURES`, `CMD_SEND`, receiver on/off), packet structs, RX URB path, TX carrier/mask logic.
- Dependencies: USB interrupt URBs, rc-core raw RX/TX APIs, completion-based command/response synchronization.
- Integration role: exposes a bidirectional rc-core device whose receive stream is device-formatted 7-byte packets and whose transmit path converts microsecond durations into carrier periods.
- Risks: initialization relies on a dummy `CMD_NOP` because cold boot drops the first packet; TX overflow is signaled asynchronously via a control response; firmware versions below `0x0205` are rejected.
- Study notes: carrier generation parameters are encoded as counts of 7-cycle and 4-cycle busy loops for a 24 MHz MCU, which is a hardware-specific TX ABI.
