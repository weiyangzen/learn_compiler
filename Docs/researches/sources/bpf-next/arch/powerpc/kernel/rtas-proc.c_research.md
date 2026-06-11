# Research: sources/bpf-next/arch/powerpc/kernel/rtas-proc.c

Source group: `group-000824-bfc53f0098eb`
Grouped report: `Docs/researches/groups/group-000824-bfc53f0098eb_research.md`

## `sources/bpf-next/arch/powerpc/kernel/rtas-proc.c`
- Purpose: exposes legacy `/proc/powerpc/rtas/*` controls for pSeries RTAS services: progress display, RTC read/write, scheduled power-on time, tone frequency/volume, sensor dump, and the user RTAS RMO buffer descriptor.
- Important symbols: `proc_rtas_init()` gates everything on `machine_is(pseries)` and an OF `rtas` node; `parse_number()` normalizes decimal user input; `ppc_rtas_*_show/write()` are the proc handlers; `ppc_rtas_find_all_sensors()` reads `rtas-sensors`; `ppc_rtas_process_sensor()` maps raw sensor tokens/states into text.
- Dependencies: heavy reliance on OF properties (`rtas-sensors`, `ibm,sensor-*`), `rtas_call()`, `rtas_function_token()`, `rtas_progress()`, `rtc_time64_to_tm()`, and `RTAS_USER_REGION_SIZE`/`rtas_rmo_buf`.
- Integration role: this is a user-visible diagnostic/control shim on top of the generic RTAS core in `rtas.c`; sensor decoding also depends on firmware-specific token conventions and location-code strings.
- Risks: global mutable state (`power_on_time`, `progress_led`, tone settings, cached `sensors`) is unsynchronized; several writes trust RTAS return semantics and only log on failure; sensor parsing assumes `len / 8` fits `MAX_SENSORS`; `/dev/mem` exposure via `rmo_buffer` pushes concurrency and safety to userspace.
- Study notes: compare with `rtas.c` for the actual call semantics and with device-tree documentation for `rtas-sensors`/`ibm,sensor-*`; the proc interface is old-style and mostly pass-through, not policy-heavy.
