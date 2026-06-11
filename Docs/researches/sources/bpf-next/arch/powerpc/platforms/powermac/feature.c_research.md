# Research: sources/bpf-next/arch/powerpc/platforms/powermac/feature.c

Source group: `group-000845-33aa4380c44b`
Grouped report: `Docs/researches/groups/group-000845-33aa4380c44b_research.md`

## `sources/bpf-next/arch/powerpc/platforms/powermac/feature.c`
- Purpose: central PowerMac feature-control layer. It maps motherboard/model detection to per-platform callbacks for enabling/disabling on-board devices, sleep/wake plumbing, GPIO/FCR toggles, modem/SCC/IDE/USB/FireWire/GMAC control, and some CPU reset support.
- Important symbols/config: global `feature_lock`; `macio_chips[]`; `pmac_mb` with `model_id`, `features`, `board_flags`; dispatcher `pmac_do_feature_call()`. Large `#ifndef CONFIG_PPC64` / `#ifdef CONFIG_PPC64` split separates classic Core99/KeyLargo behavior from G5/K2/Shasta behavior.
- Dependencies: Open Firmware device tree (`device_node`, compatibility checks, properties), mapped mac-io registers via `MACIO_*` macros, UniNorth registers via `UN_*`, PMU helpers, PCI helpers, DBDMA register layout, and low I2C support.
- Integration role: this is the platform control plane used by setup, PCI bringup, sleep, pfunc infrastructure, serial shutdown, and drivers that call `pmac_call_feature()`. `probe_macios()`, `probe_uninorth()`, `probe_motherboard()`, and `set_initial_features()` build the runtime hardware model very early.
- Risks: heavy use of hard-coded delays, magic register bits, and device-tree naming assumptions. Many callbacks mutate shared silicon state under one coarse spinlock; ordering mistakes can break resume or device discovery. Some comments explicitly document partially understood hardware behavior.
- Study notes: read top-down in three passes: discovery (`probe_*`), feature callback implementations by chipset family, then feature tables/model tables. The `pmac_mb_defs[]` table is the key map from OF model strings to behavior sets.
