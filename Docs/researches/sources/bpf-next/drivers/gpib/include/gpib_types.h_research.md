# Research: sources/bpf-next/drivers/gpib/include/gpib_types.h

Source group: `group-001306-cc0fcac85df0`
Grouped report: `Docs/researches/groups/group-001306-cc0fcac85df0_research.md`

## `sources/bpf-next/drivers/gpib/include/gpib_types.h`
Core type contract for the subsystem: `gpib_board_config`, the large `gpib_interface` vtable, queue types, pseudo-IRQ support, `gpib_board`, descriptor/status-queue/file-private structs, and locking/order comments. This is the primary integration ABI between board drivers and the common layer; most visible driver behavior is constrained by the function-pointer semantics documented here. Risks/study points are the concurrency expectations (`user_mutex` before other locks, `wait` queue semantics for timeout injection) and the many optional callbacks/bitfields that drivers may partially implement.
