# Research: sources/bpf-next/drivers/media/rc/ir-imon-decoder.c

Source group: `group-002230-019f5abb7b89`
Grouped report: `Docs/researches/groups/group-002230-019f5abb7b89_research.md`

## `sources/bpf-next/drivers/media/rc/ir-imon-decoder.c`
- rc-core raw protocol decoder/encoder for the iMON IR protocol, including the remote’s stick-as-mouse vs stick-as-keyboard behavior.
- The state machine is in `ir_imon_decode()`, with `IMON_CHKBITS` modeling the protocol’s unusual per-bit check fields; `ir_imon_decode_scancode()` also synthesizes relative mouse events and keyboard-direction remaps.
- Depends on rc-core private raw-decoder infrastructure and input reporting through `dev->input_dev`.
- Study note: this decoder is not just scancode extraction; it carries device-behavior policy (`stick_keyboard`) that mirrors what the hardware-facing iMON driver also has to manage.
