# Research: sources/bpf-next/drivers/media/rc/ir_toy.c

Source group: `group-002230-019f5abb7b89`
Grouped report: `Docs/researches/groups/group-002230-019f5abb7b89_research.md`

## `sources/bpf-next/drivers/media/rc/ir_toy.c`
- USB driver for Infrared Toy / IR Droid devices, supporting both raw receive and transmit through rc-core.
- Core logic centers on the device state machine (`STATE_IRDATA`, `STATE_COMMAND`, `STATE_TX`), command helpers (`irtoy_command()`, `irtoy_setup()`), RX parsing in `irtoy_response()`, and TX chunking in `irtoy_tx()` with device-fed pacing.
- Depends on USB bulk endpoints, completions, rc-core raw RX/TX interfaces, and device-specific ASCII/binary commands for versioning, sample mode, carrier programming, and transmit start.
- Risk/study point: RX parsing and command/TX completion share one global state variable, so unexpected incoming IR during command/TX phases is a correctness concern the code tries to mitigate by resetting and re-entering sample mode before transmission.
