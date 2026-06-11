# Research: sources/bpf-next/tools/testing/selftests/kvm/lib/arm64/handlers.S

Source group: `group-004625-3dbd4a191f23`
Grouped report: `Docs/researches/groups/group-004625-3dbd4a191f23_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/lib/arm64/handlers.S`
- Purpose: ARM64 guest exception-vector table and common save/restore stubs for routing exceptions into C.
- Key symbols: `save_registers`, `restore_registers`, `vectors`, `HANDLER`, `HANDLER_INVALID`, and generated entries like `handler_el1h_sync`.
- Dependencies/integration: each valid vector calls `route_exception(sp, vector)` from `processor.c`; invalid vectors jump directly to `kvm_exit_unexpected_exception`.
- Risks/study notes: layout/alignment is ABI-critical: vectors are placed in `.entry.text`, aligned to 0x800 overall and 0x80 per entry. Saved `sp_el1` is observational only and is not restored from handler-modified state.
