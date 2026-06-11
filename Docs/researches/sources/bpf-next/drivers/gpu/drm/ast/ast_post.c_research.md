# Research: sources/bpf-next/drivers/gpu/drm/ast/ast_post.c

Source group: `group-001613-80a06ad0f601`
Grouped report: `Docs/researches/groups/group-001613-80a06ad0f601_research.md`

## `sources/bpf-next/drivers/gpu/drm/ast/ast_post.c`
- Purpose: low-level AST GPU POST helpers for indirect MMIO access, generation-specific POST dispatch, and a memory-controller self-test path.
- Important symbols: `__ast_mindwm()` / `__ast_moutdwm()` program window registers at `0xf004`/`0xf000` then access `0x10000 + low16(addr)`; `ast_post_gpu()` selects `ast_2600_post`/`2500`/`2300`/`2100`/`2000_post()` by `AST_GEN(ast)`; `mmc_test()` and `mmc_test_burst()` drive register `0x1e6e0070` with `TIMEOUT` `5000000`.
- Dependencies: `ast_drv.h` for `struct ast_device`, `AST_GEN()`, register read/write helpers; `ast_post.h` for prototypes; generation-specific POST routines are declared elsewhere.
- Integration role: sits at early bring-up time before normal display operation, especially for VRAM/controller init and simple BMC memory-controller diagnostics.
- Risks: busy-wait loops have no sleep/backoff; failure paths return only booleans/ints with no diagnostic context; hard-coded magic MMIO addresses make hardware assumptions explicit and fragile.
- Study notes: `mmc_test()` treats bit `0x2000` as immediate failure and waits for any `0x3000` completion bit; `ast_post_gpu()` is only a dispatcher, not the actual per-generation init logic.
