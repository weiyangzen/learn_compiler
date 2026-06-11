# Research: sources/bpf-next/fs/nls/nls_base.c

Source group: `group-003626-fce60c3467a1`
Grouped report: `Docs/researches/groups/group-003626-fce60c3467a1_research.md`

## `sources/bpf-next/fs/nls/nls_base.c`
Purpose: core NLS infrastructure: UTF-8/UTF-16 helpers, runtime registration/lookup of charset tables, and a built-in `"default"` single-byte table.

Important symbols/configuration: `utf8_table[]` drives `utf8_to_utf32()` and `utf32_to_utf8()`. `utf8s_to_utf16s()` and `utf16s_to_utf8s()` handle surrogate pairs via `PLANE_SIZE`, `SURROGATE_*` constants, and endian-aware `put_utf16()` / `get_utf16()`. NLS registry state is `tables`, seeded with `default_table`, protected by `nls_lock`. Registration path is `__register_nls()` / `unregister_nls()`, lookup path is `find_nls()` + `load_nls()` using `try_then_request_module(..., "nls_%s", charset)`. `load_nls_default()` uses `CONFIG_NLS_DEFAULT`.

Dependencies/integration: depends on module refcounting (`try_module_get`, `module_put`), kernel module autoloading (`try_then_request_module`), and spinlocks. All charset modules in this subset integrate here through `register_nls()` and are later discoverable by name or alias.

Risks: UTF-8 decoder still carries 5-byte and 6-byte sequence descriptors even though valid Unicode stops at 4-byte UTF-8; the code rejects values above `UNICODE_MAX`, but the broader table is legacy-looking and worth reviewing. `utf16s_to_utf8s()` silently skips malformed surrogate cases instead of hard-failing, which is permissive behavior callers must understand. Registry lookup compares `charset` and `alias` strings under the spinlock and takes module references there; misuse outside this API could race.

Study notes: the built-in `"default"` table is an identity mapping for all 256 bytes, with ASCII-only case folding over `A-Z`/`a-z`. This file is the architectural anchor for every single-byte NLS module shown here.
