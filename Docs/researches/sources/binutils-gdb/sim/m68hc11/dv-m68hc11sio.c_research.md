# Research: sources/binutils-gdb/sim/m68hc11/dv-m68hc11sio.c

Source group: `group-000627-2b83c34b00da`
Grouped report: `Docs/researches/groups/group-000627-2b83c34b00da_research.md`

## `sources/binutils-gdb/sim/m68hc11/dv-m68hc11sio.c`
- Purpose: simulates the SCI serial controller with baud-rate timing, polling-based RX/TX, and either `stdio` or TCP socket backend.
- Important symbols/config: `struct m68hc11sio`, `backend` property, `baud_cycle`, `data_length`, periodic events `tx_poll_event`/`rx_poll_event`, register handlers for `BAUD`, `SCCR1`, `SCCR2`, `SCSR`, `SCDR`.
- Dependencies: simulator event/I/O APIs, `dv-sockser` backend, CPU interrupt update path, and m68hc11 IO register definitions.
- Integration role: wired to CPU reset and register bus; raises SCI interrupt conditions by mutating `SCSR` and calling `interrupts_update_pending`.
- Risks: SCCR2 write handling appears to clear receiver status bits in `SCCR2` rather than `SCSR`; behavior is byte-oriented only despite comments mentioning 8-bit transfers; RX is driven by periodic polling, so timing is approximate and backend-latency-dependent.
- Study notes: bootstrap mode forces a simulated 1200-baud setup on reset; reading `SCSR` latches which receive-status bits should clear on the next `SCDR` read.
