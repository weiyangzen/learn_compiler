# Research: sources/bpf-next/drivers/input/rmi4/rmi_smbus.c

Source group: `group-002029-e509d31bc4cf`
Grouped report: `Docs/researches/groups/group-002029-e509d31bc4cf_research.md`

## `sources/bpf-next/drivers/input/rmi4/rmi_smbus.c`
- Purpose: SMBus transport driver for RMI devices using the Synaptics SMBus mapping-table protocol.
- Important symbols: `struct mapping_table_entry`, `struct rmi_smb_xport`, `rmi_smb_get_command_code()` for mapping RMI addresses to SMBus command codes, `rmi_smb_{read,write}_block()`, `rmi_smb_reset()`.
- Dependencies: SMBus block read/write support, host notify capability, platform data, core transport registration, RMI suspend/resume hooks.
- Integration role: alternate low-bandwidth transport where direct 16-bit register addressing is unavailable; it programs and caches an 8-entry device-side mapping table.
- Risks: `rmi_smb_write_block()` computes `block_len = min_t(int, len, SMB_MAX_COUNT)` inside the loop, so multi-block writes use the original `len` instead of remaining `cur_len`; pointer/index decrementing also advances by `SMB_MAX_COUNT` unconditionally. That visible logic is unsafe for non-32-byte multiples. Resume also force-resets SMBus state because PS/2 may have interfered.
- Study notes: understanding the mapping-table cache is essential; reads/writes first acquire a temporary command code, then use ordinary SMBus block transactions.
