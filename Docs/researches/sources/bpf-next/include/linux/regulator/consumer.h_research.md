# Research: sources/bpf-next/include/linux/regulator/consumer.h

Source group: `group-003806-dfad2a687614`
Grouped report: `Docs/researches/groups/group-003806-dfad2a687614_research.md`

## `sources/bpf-next/include/linux/regulator/consumer.h`
Purpose: public consumer-side API of the regulator framework for device drivers. It defines operating modes, error flags, bulk acquisition structures, and the full acquisition/enable/voltage/current/load/notifier API surface.

Important symbols/config: `REGULATOR_MODE_*`, `REGULATOR_ERROR_*`, `struct regulator_bulk_data`, and many `regulator_*` / `devm_regulator_*` helpers. OF-aware getters are additionally gated by `CONFIG_OF && CONFIG_REGULATOR`.

Dependencies/integration: depends on regulator core types, suspend states, notifier chains, regmap access, and device-managed resource patterns. Under `!CONFIG_REGULATOR`, most functions degrade to stubs returning success, `-ENODEV`, or inert defaults so consumer drivers can still build.

Risks/study notes: stub semantics matter; drivers must not mistake a `NULL`/stubbed regulator path for actual hardware enablement. Bulk APIs cache per-supply return codes in `regulator_bulk_data.ret`, which is easy to overlook.
