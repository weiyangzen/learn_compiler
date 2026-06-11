# Research: sources/binutils-gdb/sim/mips/dv-tx3904sio.c

Source group: `group-000628-a6e1cfe9ea0d`
Grouped report: `Docs/researches/groups/group-000628-a6e1cfe9ea0d_research.md`

## `sources/binutils-gdb/sim/mips/dv-tx3904sio.c`
- Purpose: TX3904 serial I/O device model with MMIO registers, software FIFOs, stdio/TCP backend I/O, interrupt generation, and periodic polling.
- Important symbols/configuration: register images `slcr/slsr/sdicr/sdisr/sfcr/sbgr`, FIFO helpers, `backend` property (`tcp` or `stdio`), `tx3904sio_tickle` for moving bytes and raising TX/RX interrupt flags, and `poll_event` for periodic backend polling.
- Dependencies/integration: attaches via `reg` property, uses `dv-sockser` for TCP backend, simulator stdio/poll APIs for console backend, and raises interrupt events on `INT_PORT`.
- Risks/study notes: FIFO growth is dynamic and unbounded; read/write register semantics are byte-lane-sensitive and endian-aware; DMA mode is explicitly unsupported and aborts if enabled; periodic polling stays active once started, so behavior depends on event-queue scheduling.
