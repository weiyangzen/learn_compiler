# Research: sources/bpf-next/drivers/media/dvb-frontends/stb0899_drv.c

Source group: `group-002121-a9baa59500c2`
Grouped report: `Docs/researches/groups/group-002121-a9baa59500c2_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/stb0899_drv.c`
- Purpose: main STB0899 frontend driver implementation, covering register I/O, initialization, delivery-system switching, DiSEqC, signal metrics, attach, and the custom search hook that dispatches into `stb0899_algo.c`.
- Important symbols/config: low-level accessors (`stb0899_read_reg`, `stb0899_write_regs`, `_stb0899_read_s2reg`, `stb0899_write_s2reg`) implement the device’s split S1/S2 address model and the documented `0xf2xx/0xf6xx` read-after-access workaround; `stb0899_search()` is the DVB core-facing tune routine.
- Dependencies/integration: heavy dependence on `stb0899_config` callbacks for tuner frequency/bandwidth/gain; integrates with DVB via custom search API (`DVBFE_ALGO_CUSTOM`), SEC controls, and frontend status/stat reporting.
- Risks: `search_lock` exists in state but is unused in visible code; verbose debug macro logic is nonstandard and easy to misread; delivery-specific status/BER/SNR handling depends on cached `internal.lock` and previously read control registers, so stale state can affect reporting.
- Study notes: attach wakes the chip, validates S2 demod/FEC IDs, and seeds frontend ops; `stb0899_set_delivery()` flips multiple transport/FEC/clock registers between DVB-S, DVB-S2, and DSS modes before search starts.
