# Research: sources/binutils-gdb/gdbserver/linux-s390-ipa.cc

Source group: `group-000408-15fd13277b37`
Grouped report: `Docs/researches/groups/group-000408-15fd13277b37_research.md`

## `sources/binutils-gdb/gdbserver/linux-s390-ipa.cc`
- Purpose: S/390 IPA support for fast tracepoints: map jump-pad-collected state to regcache layout, choose IPA target descriptions from compact enums, and allocate executable jump-pad buffers.
- Important symbols/config:
  - Multiple `*_ft_collect_regmap[]` arrays encode collected-register layouts for 31-bit/64-bit, vector (`VX`), transactional execution (`TE`), and guarded storage variants.
  - `s390_regmap`/`s390_regnum` are runtime-selected globals set by `get_ipa_tdesc`.
  - `supply_fast_tracepoint_registers` and `get_raw_reg` interpret the raw jump-pad buffer using the selected map.
  - `get_ipa_tdesc(int idx)` switches on `enum s390_linux_tdesc` from the shared header and simultaneously chooses the right raw-reg mapping.
- Dependencies/integration:
  - Uses `tracepoint.h`, `linux-s390-tdesc.h`, `getauxval`, and executable `mmap`.
  - IPA peer of `linux-s390-low.cc`.
- Integration role:
  - Bridges server-selected tdesc indices to IPA register mapping and target descriptions.
  - Buffer allocation strategy differs by ABI: unconstrained on 31-bit, proximity-search below executable on s390x for branch reach.
- Risks/study notes:
  - Visible code risk in `get_raw_reg`: `if (offset >= FT_ACR(0 && offset < FT_PSWM)` appears malformed and likely intended to be a bounded range check.
  - The runtime-selected global `s390_regmap` means the IPA must be initialized against the correct tdesc before any raw register decoding.
  - The regmaps encode partial availability: some features exist in tdatas but are intentionally hidden by `-1` entries for collection ABI compatibility.
