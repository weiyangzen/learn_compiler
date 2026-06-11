# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/selftest_engine_heartbeat.h

Source group: `group-001680-e8692a03f053`
Grouped report: `Docs/researches/groups/group-001680-e8692a03f053_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/selftest_engine_heartbeat.h`
Purpose: declarations for heartbeat selftest control helpers.

Important symbols/configuration:
- Declares PM-holding and no-PM variants for disable/enable helpers.

Dependencies:
- Forward-declares `struct intel_engine_cs`.

Integration role:
- Shared utility API for other selftests that need to suppress heartbeat side effects.

Risks:
- Small surface, but misuse can leave heartbeat disabled across tests if restoration is forgotten.

Study notes:
- The split between PM and no-PM helpers matches two distinct test needs: keep engine awake vs avoid disturbing idle accounting.
