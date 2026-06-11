# Research: sources/bpf-next/drivers/input/serio/libps2.c

Source group: `group-002030-a54bcca40d14`
Grouped report: `Docs/researches/groups/group-002030-a54bcca40d14_research.md`

## `sources/bpf-next/drivers/input/serio/libps2.c`
Purpose: generic PS/2 protocol helper library for command serialization, ACK/NAK handling, response collection, and common interrupt-side parsing.  
Important symbols/configuration: `ps2_sendbyte()`, `ps2_command()`, `__ps2_command()`, `ps2_sliced_command()`, `ps2_interrupt()`, `ps2_init()`; internal flag machine (`PS2_FLAG_ACK`, `CMD`, `WAITID`, `PASS_NOACK`, etc.) and command constants like `PS2_CMD_GETID` and `PS2_CMD_RESET_BAT`.  
Dependencies/integration: uses serio pause/continue RX controls and optional shared `ps2_cmd_mutex` supplied by the port, which makes it integrate especially tightly with `i8042.c`.  
Risks/study notes: correctness depends on driver-provided `pre_receive_handler` and `receive_handler`; GETID/reset contain device-specific workarounds that can change timeout behavior; this file is protocol-critical for most PS/2 device drivers even though it is transport-agnostic.
