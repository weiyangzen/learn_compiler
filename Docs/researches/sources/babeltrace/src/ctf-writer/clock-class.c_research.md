# Research: sources/babeltrace/src/ctf-writer/clock-class.c

Source group: `group-000020-7767fb5f6c87`
Grouped report: `Docs/researches/groups/group-000020-7767fb5f6c87_research.md`

## `sources/babeltrace/src/ctf-writer/clock-class.c`
Purpose: implements mutable `bt_ctf_clock_class` state for CTF writer metadata clocks: name/description, frequency, precision, offsets, absolute flag, UUID, freeze, destroy, and deep compare.

Important symbols/configuration:
- `bt_ctf_clock_class_create(name, freq)` allocates and initializes defaults (`precision = 1`, `frequency = freq`).
- `bt_ctf_clock_class_is_valid()` only checks `clock_class && clock_class->name`.
- All setters enforce `!frozen` and mostly validate input.
- `validate_freq()` rejects `0` and `UINT64_MAX`.
- `bt_ctf_clock_class_compare()` compares all persisted properties.

Dependencies/integration:
- Uses GLib `GString`, Babeltrace shared object/refcount helpers, UUID helpers, identifier validation, and logging/assert macros.
- This is the underlying metadata model used by [`clock.c`](#sourcesbabeltracesrcctf-writerclockc) and by integer field types that map timestamps to a clock class in [`field-types.c`](#sourcesbabeltracesrcctf-writerfield-typesc).

Risks:
- `bt_ctf_clock_class_set_description()` overwrites `description` with `g_string_new()` without freeing an existing string first; repeated calls leak.
- `bt_ctf_clock_class_set_frequency()` returns success when `validate_freq()` fails because it falls through with `ret == 0`.
- `bt_ctf_clock_class_compare()` has a visible bug in description comparison: it compares `name->str` again instead of `description->str`, so differing descriptions can compare equal.
- `bt_ctf_clock_class_compare()` assumes `name` is non-NULL and dereferences directly; callers must only compare valid instances.

Study notes:
- Freeze is a hard mutability boundary once the clock class is attached elsewhere.
- The validity model is intentionally weak: “valid” means “named”, not fully semantically complete.
- Compare logic matters because mapped clock-class equality in field types depends on it.
