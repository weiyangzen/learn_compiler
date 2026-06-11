# Research: sources/bpf-next/drivers/firmware/arm_ffa/common.h

Source group: `group-001288-0cd2f3718059`
Grouped report: `Docs/researches/groups/group-001288-0cd2f3718059_research.md`

## `sources/bpf-next/drivers/firmware/arm_ffa/common.h`
- Purpose: small shared header for FF-A bus/driver/transport code.
- Important symbols/config: `ffa_value_t` aliases SMCCC register layout; `ffa_fn` defines transport invocation signature; declares `ffa_device_is_valid`, `ffa_device_match_uuid`, and `ffa_transport_init`.
- Dependencies/integration: bridges generic FF-A code to ARM SMCCC transport when `CONFIG_ARM_FFA_SMCCC` is set; otherwise `ffa_transport_init()` is an inline `-EOPNOTSUPP`.
- Risks: transport availability is compile-time hidden behind the inline stub, so callers must handle `-EOPNOTSUPP` cleanly.
- Study notes: this header marks the hard boundary between FF-A core logic and conduit-specific firmware-call mechanics.
