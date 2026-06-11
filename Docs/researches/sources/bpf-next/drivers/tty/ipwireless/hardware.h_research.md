# Research: sources/bpf-next/drivers/tty/ipwireless/hardware.h

Source group: `group-003373-98b8a6bb7f1f`
Grouped report: `Docs/researches/groups/group-003373-98b8a6bb7f1f_research.md`

## `sources/bpf-next/drivers/tty/ipwireless/hardware.h`
- Purpose: public hardware-layer API for the IPWireless driver.
- Important symbols/configuration: control-line bitmask definitions `IPW_CONTROL_LINE_*`; opaque `struct ipw_hardware`; exported lifecycle, init, IRQ, packet-send, modem-control, and network-association functions.
- Dependencies: upper layers depend on this header for the hardware abstraction; implementation expectations include IRQ-context safety for `ipwireless_interrupt()` and lifecycle ordering around `ipwireless_stop_interrupts()`.
- Integration role: defines the contract between `hardware.c` and the rest of the combined driver object listed in the Makefile.
- Risks and study notes: API is small but stateful; callers must respect version-specific init flow (`init_hardware_v1` vs `init_hardware_v2_v3`) and stop/free ordering that is only documented in the implementation.
