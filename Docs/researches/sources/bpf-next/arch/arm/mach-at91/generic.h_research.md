# Research: sources/bpf-next/arch/arm/mach-at91/generic.h

Source group: `group-000696-1236501a94fe`
Grouped report: `Docs/researches/groups/group-000696-1236501a94fe_research.md`

## `sources/bpf-next/arch/arm/mach-at91/generic.h`
Internal AT91 header exposing PM init entry points when `CONFIG_PM` is enabled and stubbed no-op inline versions otherwise. Its role is to let machine descriptor files call family-specific PM setup without scattering `#ifdef CONFIG_PM` logic.
