# Research: sources/bpf-next/drivers/char/ipmi/ipmi_si_mem_io.c

Source group: `group-001086-67a273889ad8`
Grouped report: `Docs/researches/groups/group-001086-67a273889ad8_research.md`

## `sources/bpf-next/drivers/char/ipmi/ipmi_si_mem_io.c`
- Purpose: memory-mapped I/O backend for the IPMI system-interface layer; fills `struct si_sm_io` function pointers and maps/releases register space.
- Important symbols: `intf_mem_in{b,w,l}()` and `intf_mem_out{b,w,l}()` implement 8-bit logical register access over 1/2/4-byte physical registers using `regspacing` and `regshift`; optional `mem_inq()/mem_outq()` exists behind `#ifdef readq`.
- Setup flow: `ipmi_si_mem_setup()` validates `addr_data` and `regsize`, requests each register region separately with `request_mem_region()`, computes a minimal `mapsize`, `ioremap()`s the span, then installs `io_cleanup = mem_cleanup`.
- Dependencies/integration: depends on Linux MMIO helpers from `<linux/io.h>` and `ipmi_si.h`; used by higher-level discovery code such as PCI/platform paths when `addr_space == IPMI_MEM_ADDR_SPACE`.
- Risks/study notes: `intf_mem_outw()` uses `writeb()` despite 2-byte register mode, unlike `outl()/outq()` for larger widths; worth checking if intentional for hardware semantics. Region claiming is per-register to tolerate disjoint ACPI reservations.
