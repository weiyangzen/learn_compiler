# Research: sources/bpf-next/include/uapi/linux/can/bcm.h

Source group: `group-003867-5f56a603ebe5`
Grouped report: `Docs/researches/groups/group-003867-5f56a603ebe5_research.md`

## `sources/bpf-next/include/uapi/linux/can/bcm.h`
Defines the Broadcast Manager socket protocol ABI on top of base CAN frames. Main elements are `struct bcm_timeval`, `struct bcm_msg_head` with appended `can_frame[]`, the opcode enum (`TX_SETUP`, `RX_SETUP`, `RX_CHANGED`, etc.), and behavior flags like `SETTIMER`, `TX_ANNOUNCE`, `RX_CHECK_DLC`, and `CAN_FD_FRAME`. Its only direct dependency is `linux/can.h`, and it integrates as a stateful userspace<->kernel control protocol for cyclic transmit and filtered receive jobs. Risk is that `struct bcm_timeval` uses `long`, so 32/64-bit ABI differences matter; consumers need exact native UAPI layout matching.
