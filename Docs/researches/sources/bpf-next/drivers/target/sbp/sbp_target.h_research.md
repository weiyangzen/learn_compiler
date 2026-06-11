# Research: sources/bpf-next/drivers/target/sbp/sbp_target.h

Source group: `group-003356-69b828ab843c`
Grouped report: `Docs/researches/groups/group-003356-69b828ab843c_research.md`

## `sources/bpf-next/drivers/target/sbp/sbp_target.h`
- Purpose: protocol/ABI header for the SBP target driver. It defines on-wire SBP field extraction macros, status codes, state constants, protocol structs, and the in-kernel session/login/request objects used by `sbp_target.c`.
- Important symbols: bitfield helpers like `LOGIN_ORB_*`, `CMDBLK_ORB_*`, `STATUS_BLOCK_*`; protocol structs `sbp_command_block_orb`, `sbp_management_orb`, `sbp_status_block`, `sbp_login_response_block`; runtime objects `sbp_session`, `sbp_login_descriptor`, `sbp_target_agent`, `sbp_target_request`, `sbp_management_agent`.
- Dependencies: Linux FireWire types, workqueues, spinlocks, and target-core base types. `TRANSPORT_SENSE_BUFFER` from target core sizes `sense_buf`.
- Integration role: this is the contract layer between FireWire/SBP parsing and the target-core fabric implementation. The inline pointer helpers (`sbp2_pointer_to_addr`, `addr_to_sbp2_pointer`) encode/decode SBP 48-bit addresses used throughout the driver.
- ABI relevance: the struct layouts and bit macros mirror SBP-2 object formats, so correctness depends on big-endian field handling and exact field sizing. `sbp2_pointer_to_addr()` masks the high 16 bits and clears low alignment bits, matching SBP pointer encoding.
- Visible risks: the header centralizes protocol magic values, so mistakes here would corrupt every ORB/status path; several state machines are only integer constants rather than enums; the runtime structs expose raw pointers (`sess`, `card`, `request`) that require disciplined lifetime handling in the C file.
- Study notes: read this first before `sbp_target.c`; it makes the ORB/status packing and the driver’s state transitions much easier to decode.
