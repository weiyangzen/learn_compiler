# Research: sources/bpf-next/arch/alpha/lib/callback_srm.S

Source group: `group-000680-1f2c354ef0ae`
Grouped report: `Docs/researches/groups/group-000680-1f2c354ef0ae_research.md`

## `sources/bpf-next/arch/alpha/lib/callback_srm.S`
- Purpose: assembly wrappers for SRM firmware callbacks plus `srm_fixup`, exporting console/environment entrypoints when SRM is enabled.
- Important symbols/config: `srm_dispatch` reads callback metadata embedded after each wrapper, loads HWRPB CRB dispatch descriptors, and jumps using VMS calling conventions; `CALLBACK(...)` macro emits wrappers like `callback_puts`, `callback_getenv`; weak globals `alpha_using_srm` and `callback_init_done` are provided for boot/header code.
- Dependencies/integration/risk: conditioned by `CONFIG_ALPHA_SRM`/`CONFIG_ALPHA_GENERIC`; firmware ABI details are hard-coded (CRB offsets, wrapper word packing), so any mismatch is catastrophic and hard to debug.
