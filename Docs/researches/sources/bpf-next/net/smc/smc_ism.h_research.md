# Research: sources/bpf-next/net/smc/smc_ism.h

Source group: `group-004141-c6b5e113566b`
Grouped report: `Docs/researches/groups/group-004141-c6b5e113566b_research.md`

## `sources/bpf-next/net/smc/smc_ism.h`
Purpose: declarations and helpers for the SMC-D/ISM layer.

Important symbols/config:
- Types: `smcd_dev_list`, `smc_ism_vlanid`, `smc_ism_seid`.
- Capability and lifecycle APIs: VLAN, DMB, shutdown, EID, init/exit, netlink.
- Inline helpers: `smc_ism_write`, `smc_ism_is_emulated`, `smc_ism_is_loopback`, `copy_to_smcdgid`, `copy_to_dibsgid`.

Dependencies/integration:
- Exposes the SMC-D adapter interface to core and diagnostic code.
- Encodes the fabric-ID convention for emulated ISM devices.

Risks:
- Byte-order conversion helpers are critical for peer identity matching and event signaling.
- `smc_ism_write` reduces device `move_data` semantics to `0`/negative status only.

Study notes:
- This header is the quickest reference for SMC-D-only branches seen throughout `smc_core.c`.
