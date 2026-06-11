# Research: sources/bpf-next/drivers/char/ipmi/ipmi_si_port_io.c

Source group: `group-001086-67a273889ad8`
Grouped report: `Docs/researches/groups/group-001086-67a273889ad8_research.md`

## `sources/bpf-next/drivers/char/ipmi/ipmi_si_port_io.c`
- Purpose: port-I/O backend for SI interfaces using x86-style `inb/outb` accessors.
- Important symbols: `port_in{b,w,l}()` and `port_out{b,w,l}()` apply `regspacing`/`regshift` and expose logical byte access; `port_cleanup()` releases each claimed port region.
- Setup flow: `ipmi_si_port_setup()` validates `addr_data`, selects accessors by `regsize` (1/2/4 only), requests each register port separately with `request_region()`, and installs `io_cleanup`.
- Dependencies/integration: paired with `ipmi_si_mem_setup()`; used when higher-level discovery selects `IPMI_IO_ADDR_SPACE`.
- Risks/study notes: same “request each register separately” pattern as MMIO path to avoid disjoint firmware reservations. No 8-byte port mode support.
