# Research: sources/bpf-next/arch/arm/include/asm/kasan.h

Source group: `group-000692-6d084011f515`
Grouped report: `Docs/researches/groups/group-000692-6d084011f515_research.md`

## `sources/bpf-next/arch/arm/include/asm/kasan.h`
Purpose: ARM KASAN entry declarations and scale definition. With `CONFIG_KASAN`, it includes `kasan_def.h`, sets `KASAN_SHADOW_SCALE_SHIFT`, and exposes `kasan_early_init()`/`kasan_init()`; otherwise `kasan_init()` stubs out. Integration role is early and normal kernel address-sanitizer init. Risks/study: actual address-space layout is delegated to `kasan_def.h`.
