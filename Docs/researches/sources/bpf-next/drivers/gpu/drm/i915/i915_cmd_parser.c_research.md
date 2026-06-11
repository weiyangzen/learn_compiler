# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_cmd_parser.c

Source group: `group-001688-f346631be8c1`
Grouped report: `Docs/researches/groups/group-001688-f346631be8c1_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_cmd_parser.c`
- Purpose: software batch-buffer command parser/validator for privileged or security-sensitive engines/platforms.
- Important symbols: command descriptor/table types, large static command and register whitelist tables, `intel_engine_init_cmd_parser()`, `intel_engine_cleanup_cmd_parser()`, `intel_engine_cmd_parser()`, `check_cmd()`, `check_bbstart()`, `copy_batch()`, and `i915_cmd_parser_get_version()`.
- Dependencies/integration: tied to engine class/generation, GPU command encodings, MMIO register definitions, GEM object mapping/caching rules, VMA offsets, and engine flags (`I915_ENGINE_REQUIRES_CMD_PARSER`, `I915_ENGINE_USING_CMD_PARSER`).
- Risks: security-critical. Correctness depends on sorted tables, accurate length decoding, proper whitelist coverage, and correct trampoline fallback semantics. Misclassification can either over-restrict userspace or allow unsafe command/register/memory access.
- Study notes: file is table-driven first, parser second. Read initialization logic to know which engines/platforms actually use which tables.
