# Research: sources/bpf-next/drivers/tty/ipwireless/tty.h

Source group: `group-003374-441932b2f89c`
Grouped report: `Docs/researches/groups/group-003374-441932b2f89c_research.md`

## `sources/bpf-next/drivers/tty/ipwireless/tty.h`
- Purpose: public TTY-layer declarations for the IPWireless driver.
- Important symbols/configuration: lifecycle APIs (`ipwireless_tty_init`, `ipwireless_tty_release`, `ipwireless_tty_create`, `ipwireless_tty_free`) plus ingress helpers for received data and control-line changes.
- Dependencies: forward declarations only, with PCMCIA headers included for shared type environment.
- Integration role: this header is consumed by driver init/teardown and by the network layer when delivering data/control notifications to tty instances.
- Risks: interface is intentionally narrow; callers must honor the documented ordering note from `tty.c` that `ipwireless_tty_free()` must run before network destruction.
- Study notes: the small API surface helps separate tty concerns from the rest of the driver, even though actual lifetime coupling remains tight.
