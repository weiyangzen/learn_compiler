# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/mock_engine.h

Source group: `group-001680-e8692a03f053`
Grouped report: `Docs/researches/groups/group-001680-e8692a03f053_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/mock_engine.h`
Purpose: declaration surface for the mock engine used by selftests.

Important symbols/configuration:
- `struct mock_engine` embeds `struct intel_engine_cs` and adds `hw_lock`, `hw_queue`, `hw_delay`.
- Declares factory/init/flush/reset/free functions.

Dependencies:
- Includes list/spinlock/timer headers and `gt/intel_engine.h`.

Integration role:
- Allows selftest code to instantiate a fake engine with the same top-level type shape as production engines.

Risks:
- Declares `mock_engine_free()` but no definition is visible in the provided subset; callers must rely on other teardown paths or external implementation.

Study notes:
- The struct layout shows the mock layer is intentionally thin: most behavior is inherited from `intel_engine_cs`.
