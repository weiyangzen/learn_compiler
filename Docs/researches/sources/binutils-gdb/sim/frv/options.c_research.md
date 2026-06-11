# Research: sources/binutils-gdb/sim/frv/options.c

Source group: `group-000613-1f437af9bb5d`
Grouped report: `Docs/researches/groups/group-000613-1f437af9bb5d_research.md`

## `sources/binutils-gdb/sim/frv/options.c`
- Purpose: registers FRV simulator CLI options and applies them to simulator state, mainly profiling, cache geometry, timer interrupt injection, and memory latency.
- Important symbols/config: `frv_options[]` exposes `--data-cache`, `--insn-cache`, `--profile-cache`, `--profile-parallel`, `--timer`, `--memory-latency`, plus `-p/--profile`. `OPTION_START`-relative enum values identify FRV-only switches.
- Core helpers: `parse_size` wraps `strtoul`; `check_pow2` validates cache dimensions; `parse_cache_option` parses `WAYS[,SETS[,LINESIZE]]` and pushes settings into each `FRV_CACHE`, then calls `frv_cache_init`.
- Dependencies/integration: tightly coupled to simulator-wide macros/types from `sim-main.h` and `sim-options.h` such as `SIM_DESC`, `STATE_CPU`, `CPU_DATA_CACHE`, `CPU_INSN_CACHE`, `WITH_PROFILE_*`, `set_profile_option_mask`, `sim_profile_set_option`, and global `frv_interrupt_state`.
- Risks: parsing is permissive and mostly ignores trailing junk; `check_pow2` treats `0` as acceptable, so zero works as an implicit “use default” sentinel only if downstream `frv_cache_init` honors that convention; option handling mutates global/per-CPU state directly with little validation beyond timer interrupt range.
- Study notes: this is the control-plane entry for FRV simulation knobs; follow `frv_cache_init`, `frv_interrupt_state`, and profile option helpers to see how command-line flags alter timing/profiling behavior.
