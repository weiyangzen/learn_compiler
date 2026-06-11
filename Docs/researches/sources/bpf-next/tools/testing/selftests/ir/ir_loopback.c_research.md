# Research: sources/bpf-next/tools/testing/selftests/ir/ir_loopback.c

Source group: `group-004621-0eb36ac0bd3b`
Grouped report: `Docs/researches/groups/group-004621-0eb36ac0bd3b_research.md`

## `sources/bpf-next/tools/testing/selftests/ir/ir_loopback.c`
- Purpose: sends LIRC scancodes through `rc-loopback` and verifies decoded receive-side scancodes across multiple IR protocols.
- Important symbols: `protocols[]` table, `lirc_open()`, `TEST_SCANCODES`, per-protocol filtering for edge cases (`NECX`, `NEC32`, `RCMM32`, `RC6_MCE`).
- Dependencies/config: uses `linux/lirc.h`, `/sys/class/rc/<rcN>/protocols`, `/dev/lirc*`, `poll()`, and `kselftest.h`.
- Integration role: functional decoder/encoder loopback coverage for rc-core and lirc userspace ABI.
- Risks: uses a 1-second poll but does not check `poll()`’s return value before reading; failures are reported as test errors rather than hard aborts for individual scancodes. Decoder/device discovery assumes a `lirc*` child under `/sys/class/rc/<rcN>`.
- Study notes: the protocol table is the key artifact; each entry binds an rc protocol enum, human name, allowed random mask, and decoder sysfs string.
