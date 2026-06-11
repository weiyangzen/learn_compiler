# Research: sources/babeltrace/src/cpp-common/vendor/fmt/core.h

Source group: `group-000016-20b51d6dbfa6`
Grouped report: `Docs/researches/groups/group-000016-20b51d6dbfa6_research.md`

## `sources/babeltrace/src/cpp-common/vendor/fmt/core.h`
- Purpose: compatibility shim; preserves older include path while redirecting users to `format.h`.
- Important symbols/configuration: no new symbols; file only includes `format.h` and comments that `core.h` may be removed in future.
- Dependencies: `format.h` only.
- Integration role: source-compatibility layer for consumers expecting `fmt/core.h` in this vendored snapshot.
- Risks:
  - Provides no isolation from `format.h`; any ABI/API changes in `format.h` still flow through.
  - Comment signals future removal upstream, so downstream code should not treat this include path as stable.
- Study notes: negligible implementation value; useful mainly as a packaging/compatibility marker.
