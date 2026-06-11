# Research: sources/bpf-next/drivers/gpu/drm/tegra/firewall.c

Source group: `group-001810-e5088fdec427`
Grouped report: `Docs/researches/groups/group-001810-e5088fdec427_research.md`

## `sources/bpf-next/drivers/gpu/drm/tegra/firewall.c`
- Purpose: validates host1x command streams before submission, primarily by ensuring address-register writes point only into mapped submit buffers and that class/opcode usage is allowed.
- Important symbols: `tegra_drm_fw_validate()`, helpers `fw_check_addr_valid()`, `fw_check_reg()`, `fw_check_regs_seq()`, `fw_check_class()`, and the local HOST1X opcode enum.
- Dependencies/integration: depends on submit-time state (`tegra_drm_submit_data`, used mappings), and per-client policy hooks `is_addr_reg` / `is_valid_class`. This is a security boundary for user-submitted pushbuffers.
- Risks/study notes: unsupported opcodes immediately fail. `SETPYLD` gates `_W` opcodes, so malformed streams without payload are rejected early. Validation only sees registers/classes known by client ops; gaps there weaken protection.
