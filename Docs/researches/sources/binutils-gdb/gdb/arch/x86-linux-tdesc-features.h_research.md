# Research: sources/binutils-gdb/gdb/arch/x86-linux-tdesc-features.h

Source group: `group-000281-e1bda254c644`
Grouped report: `Docs/researches/groups/group-000281-e1bda254c644_research.md`

## `sources/binutils-gdb/gdb/arch/x86-linux-tdesc-features.h`
- Purpose: public interface for x86/Linux xstate-feature masking and index conversion helpers.
- Important symbols: declarations for `x86_linux_{amd64,x32,i386}_xstate_bv_feature_mask`, plus conditional `x86_linux_xstate_bv_to_tdesc_idx`, `*_tdesc_count`, and `x86_linux_tdesc_idx_to_xstate_bv`.
- Dependencies/integration: used by both gdbserver and in-process agent builds; gated APIs reflect which side needs which direction of conversion.
- Risks/study notes: comments clarify that the bitmap includes both user and supervisor components. Any mismatch between `GDBSERVER` and `IN_PROCESS_AGENT` builds would break index round-tripping.
