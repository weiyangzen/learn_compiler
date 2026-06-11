# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/conn.h

Source group: `group-001732-a016d96de849`
Grouped report: `Docs/researches/groups/group-001732-a016d96de849_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/conn.h`
Declares `nvif_conn`, a display connector object with discovered connector type and event construction helpers. It depends on `object.h`, `event.h`, and forward-declared `nvif_disp`; its role is the object-oriented wrapper around `if0011` connector ABI, with low-level risk around handle/id confusion since `nvif_conn_id()` returns `object.handle`.
