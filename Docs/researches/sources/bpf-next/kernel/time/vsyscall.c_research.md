# Research: sources/bpf-next/kernel/time/vsyscall.c

Source group: `group-003941-87a14728a8f9`
Grouped report: `Docs/researches/groups/group-003941-87a14728a8f9_research.md`

## `sources/bpf-next/kernel/time/vsyscall.c`
- Purpose: Generic kernel-side updater for VDSO/vsyscall time data, including realtime/monotonic/raw/boottime/TAI basetimes and timezone data.
- Important symbols:
  - `fill_clock_configuration()`: copies cycle/mask/mult/shift and optionally `max_cycles`.
  - `update_vdso_time_data()`: populates high-resolution monotonic, boottime, raw, and TAI basetimes from `struct timekeeper`.
  - `update_vsyscall()`: top-level write-side update of shared `vdso_time_data`, including coarse clocks and `hrtimer_res`.
  - `update_vsyscall_tz()`: updates timezone fields.
  - `vdso_time_update_aux()` under `CONFIG_POSIX_AUX_CLOCKS`: updates auxiliary clock slots for additional timekeepers.
  - `vdso_update_begin()` / `vdso_update_end()`: arch-facing helpers that bracket direct VDSO data edits under timekeeper lock and VDSO seqcount invalidation.
- Dependencies/configuration:
  - Depends on `struct timekeeper`, `tk_read_base`, VDSO datapage structures, and arch hooks such as `__arch_update_vdso_clock()` and `__arch_sync_vdso_time_data()`.
  - `CONFIG_GENERIC_VDSO_OVERFLOW_PROTECT` adds `max_cycles`.
  - `CONFIG_POSIX_AUX_CLOCKS` enables aux clock publishing.
- Integration role:
  - Bridges the timekeeping core to the architecture-neutral VDSO shared page layout consumed by user-space fast time syscalls.
  - Uses VDSO write-begin/end helpers to keep readers from seeing inconsistent snapshots.
- Risks:
  - Time normalization loops are manual; errors here would corrupt user-visible clock readings.
  - Aux clock update depends on `tk->id - TIMEKEEPER_AUX_FIRST` indexing and `clock_valid`; wrong IDs or validity handling would target the wrong slot or expose unsupported clocks.
  - `vdso_update_begin/end()` must stay paired with architecture expectations around seqcount invalidation and memory synchronization.
- Study notes:
  - `CS_HRES_COARSE` is used as the slot holding both hres and coarse basetimes here; naming is worth tracking when comparing to VDSO readers.
  - `update_vsyscall()` intentionally skips high-resolution updates when `vdso_clock_mode == VDSO_CLOCKMODE_NONE`, but still refreshes coarse data and resolution.
