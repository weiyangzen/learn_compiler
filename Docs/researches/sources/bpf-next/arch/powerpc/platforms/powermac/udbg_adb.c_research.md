# Research: sources/bpf-next/arch/powerpc/platforms/powermac/udbg_adb.c

Source group: `group-000846-0371127538d5`
Grouped report: `Docs/researches/groups/group-000846-0371127538d5_research.md`

## `sources/bpf-next/arch/powerpc/platforms/powermac/udbg_adb.c`
- Purpose: Early debug console/input shim that layers ADB keyboard polling and optional BootX text output on top of an existing `udbg` backend.
- Important symbols/config: captures previous callbacks in `udbg_adb_old_*`; `input_type` selects PMU vs CUDA polling; `udbg_adb_local_getc()` implements xmon keyboard handling with ADB scancode translation tables under `CONFIG_BOOTX_TEXT`.
- Dependencies/integration: integrates with global `udbg_putc/getc/getc_poll`, BootX text renderer (`btext_*`), ADB polling (`pmu_poll_adb`, `cuda_poll`), and OF keyboard discovery.
- Risks/study notes: initialization is intentionally order-sensitive because it patches the active debug backend; input support is best-effort and may leave output-only btext enabled when no ADB keyboard is found. The xmon path uses global state (`xmon_wants_key`, `xmon_adb_keycode`, shift state), so it is worth reading alongside xmon input handling.
