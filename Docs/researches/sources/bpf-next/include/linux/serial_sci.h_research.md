# Research: sources/bpf-next/include/linux/serial_sci.h

Source group: `group-003811-ff700a36cf12`
Grouped report: `Docs/researches/groups/group-003811-ff700a36cf12_research.md`

## `sources/bpf-next/include/linux/serial_sci.h`
- Purpose: generic platform description header for SuperH SCI/SCIF/HSCIF serial variants.
- Important symbols: `SCSCR_*` control bits; regtype enum `SCIx_*_REGTYPE` describing hardware register layout families; `struct plat_sci_port` carrying per-port type, `upf_t` flags, sampling rate, initial `scscr`, optional `regtype`, and `ops`.
- Dependencies/configuration: depends on `serial_core.h` and `sh_dma.h`; `struct plat_sci_port_ops` exposes `init_pins()` for platform pinmux/pad setup tied to termios `cflag`.
- Integration role: board/platform data handed to SCI-family drivers so one driver can support multiple register maps and initialization policies.
- Risks: wrong `regtype` or `sampling_rate` will break register interpretation or baud generation; the API is platform-data-oriented and thus sensitive to stale board definitions.
- Study notes: the header is minimal but important for separating generic SCI logic from SoC-specific pin/control setup.
