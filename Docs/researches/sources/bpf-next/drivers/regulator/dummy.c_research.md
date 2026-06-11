# Research: sources/bpf-next/drivers/regulator/dummy.c

Source group: `group-003124-1c3f57c9e987`
Grouped report: `Docs/researches/groups/group-003124-1c3f57c9e987_research.md`

## `sources/bpf-next/drivers/regulator/dummy.c`
- Purpose: registers a global always-on dummy regulator for systems/testing setups that need a placeholder supply.
- Important symbols: exported global `dummy_regulator_rdev`; static `dummy_initdata` sets `always_on`; `regulator_dummy_init()` creates a faux device named `"reg-dummy"` whose probe registers the regulator.
- Dependencies: faux device framework, regulator core, shared declaration in `dummy.h`.
- Integration role: likely initialized by regulator core startup so consumer lookups can fall back to a harmless dummy provider.
- Risks/study notes: `dummy_ops` is empty, so this is a pure placeholder with no controllable behavior; lifetime is tied to the faux device.
