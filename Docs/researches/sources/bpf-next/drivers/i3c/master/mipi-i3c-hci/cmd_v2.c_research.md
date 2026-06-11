# Research: sources/bpf-next/drivers/i3c/master/mipi-i3c-hci/cmd_v2.c

Source group: `group-001919-1e5c17198b28`
Grouped report: `Docs/researches/groups/group-001919-1e5c17198b28_research.md`

## `sources/bpf-next/drivers/i3c/master/mipi-i3c-hci/cmd_v2.c`
- Purpose: builds HCI v2.0 unified command descriptors and v2-style DAA; code explicitly notes the spec is still in flux.
- Important symbols: unified transfer macros `CMD_U*`, address assignment macros `CMD_A*`, rate selectors from `xfer_mode_rate.h`, exported ops `mipi_i3c_hci_cmd_v2`.
- Core logic: `hci_cmd_v2_prep_private_xfer()` emits unified descriptors and inlines up to 5 write bytes in IDB fields; `hci_cmd_v2_prep_ccc()` handles raw/direct CCC framing differences by optionally treating a direct CCC as a private transfer.
- Dependencies/integration: unlike v1, private transfers use on-wire device addresses (`dev->info.dyn_addr` or `dev->addr`) rather than DAT indices; rate fields are derived from live bus speeds with `get_i3c_rate_idx()` / `get_i2c_rate_idx()`.
- DAA path: `hci_cmd_v2_daa()` runs two transfers per discovered target, first to read 8 bytes of identity, second to assign the dynamic address; PID/BCR/DCR are extracted directly from the returned buffer rather than a DCT table.
- Risks/study notes: the raw-CCC path is subtle because `IDB_COUNT` sometimes includes the CCC opcode byte and sometimes not; rate/mode indices are assumed valid fixed indices and there is no verification against parsed extended-capability tables.
