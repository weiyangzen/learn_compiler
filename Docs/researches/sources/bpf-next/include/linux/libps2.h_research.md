# Research: sources/bpf-next/include/linux/libps2.h

Source group: `group-003770-796ebe5a8e9b`
Grouped report: `Docs/researches/groups/group-003770-796ebe5a8e9b_research.md`

## `sources/bpf-next/include/linux/libps2.h`
Defines the generic PS/2 command/receive helper layer. `struct ps2dev` holds serio linkage, command serialization/waiting state, response buffer, NAK byte, and pluggable pre-receive/main receive handlers; APIs cover command send/drain lifecycle and the shared interrupt handler.

Integration role is to let keyboard/mouse drivers reuse robust PS/2 transaction handling atop serio. Risk/study points are concurrent command execution (`cmd_mutex`), interrupt-vs-command state transitions via `flags/cmdcnt`, and correct use of `pre_receive_handler` to classify bytes as process/ignore/error.
