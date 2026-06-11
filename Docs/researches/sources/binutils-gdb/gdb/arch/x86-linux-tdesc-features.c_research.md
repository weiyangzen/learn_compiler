# Research: sources/binutils-gdb/gdb/arch/x86-linux-tdesc-features.c

Source group: `group-000281-e1bda254c644`
Grouped report: `Docs/researches/groups/group-000281-e1bda254c644_research.md`

## `sources/binutils-gdb/gdb/arch/x86-linux-tdesc-features.c`
- Purpose: centralizes which XSAVE/XSTATE bits matter for Linux x86 target-description creation, and converts between bitmaps and compact cache/IPC indices.
- Important symbols: `struct x86_xstate_feature`, `x86_linux_all_xstate_features[]`, the three `*_xstate_bv_feature_mask_*` constexpr builders, `x86_linux_xstate_bv_to_tdesc_idx` under `GDBSERVER`, and `x86_linux_tdesc_idx_to_xstate_bv` / `*_tdesc_count` under `IN_PROCESS_AGENT`.
- Dependencies/integration: depends on feature-bit constants from `x86-xstate.h`. It sits between Linux register-feature discovery and the tdesc caches/gdbserver-to-IPA protocol.
- Risks/study notes: table order is semantically important because it defines bit positions in the generated index; changing order is effectively a wire-format change for gdbserver/IPA coordination. The table also encodes per-ABI filtering, so adding new xstate features requires updating both masks and index mapping logic.
