# Research: sources/cargo/src/cargo/util/sqlite.rs

## Purpose
This module provides a few small SQLite integration helpers for Cargo, especially schema migration orchestration and support for persisting `InternedString`.

## Important APIs/Data Structures
- `impl FromSql for InternedString` and `impl ToSql for InternedString` bridge the interner type into `rusqlite`.
- `type Migration = Box<dyn Fn(&Connection) -> CargoResult<()>>` defines one schema/data migration step.
- `basic_migration(stmt)` wraps a static SQL statement as a migration.
- `migrate(conn, migrations)` applies unapplied migrations using `pragma_user_version`.

## Control Flow
- `migrate` opens an exclusive transaction, reads `pragma_user_version`, and runs only the slice of migrations after the current version.
- After applying pending migrations, it updates `user_version` to the migration list length and commits.
- `basic_migration` executes one SQL statement and returns `Ok(())` on success.

## Dependencies
- Uses `rusqlite::{Connection, TransactionBehavior}` and the local `InternedString`.

## Integration Points
- Intended to be called immediately after opening any Cargo-managed SQLite database.
- Comments explicitly note that file locking from `flock.rs` is expected outside the database in most normal cases.

## Risks
- Migration ordering is positional; removing or reordering entries is incompatible.
- The implementation assumes migrations are backwards-compatible and additive.
- Exclusive transactions can block other readers or writers.

## Test/Build Signals
This file has a local test confirming that running migrations twice correctly applies only newly added steps.
