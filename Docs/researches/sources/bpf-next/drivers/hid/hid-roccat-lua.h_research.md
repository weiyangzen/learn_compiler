# Research: sources/bpf-next/drivers/hid/hid-roccat-lua.h

Source group: `group-001865-01eef3c6c03d`
Grouped report: `Docs/researches/groups/group-001865-01eef3c6c03d_research.md`

## `sources/bpf-next/drivers/hid/hid-roccat-lua.h`
Purpose: minimal protocol/state header for Lua.

Important symbols/configuration: only `LUA_SIZE_CONTROL`, `LUA_COMMAND_CONTROL`, and `struct lua_device { struct mutex lua_lock; }` are defined. There is no event or profile schema here.

Integration role and risks: the driver’s ABI surface is effectively just one 8-byte control blob. Risk is that the protocol semantics are completely opaque from this header alone.

Study notes: small enough that the `.c` file contains nearly all behavior.
