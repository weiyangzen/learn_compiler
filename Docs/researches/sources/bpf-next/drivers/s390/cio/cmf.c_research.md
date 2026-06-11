# Research: sources/bpf-next/drivers/s390/cio/cmf.c

Source group: `group-003156-875e7690b54f`
Grouped report: `Docs/researches/groups/group-003156-875e7690b54f_research.md`

## `sources/bpf-next/drivers/s390/cio/cmf.c`
Purpose: per-device Channel Measurement Facility support, including basic vs extended measurement blocks, sysfs exposure, enable/disable/reset, and safe copying of hardware-updated counters.

- Important symbols: `struct cmb_operations` abstracts format-specific alloc/set/read/reset logic; `cmbops_basic` uses a global contiguous `struct cmb` array, while `cmbops_extended` uses per-device `struct cmbe` from a slab cache; `enable_cmf()` / `disable_cmf()` manage sysfs and SCHIB measurement settings.
- Measurement semantics: raw hardware times are converted from 128-microsecond units via `time_to_nsec()` / `time_to_avg_nsec()`; average utilization is computed from accumulated connect/pending/disconnect time versus elapsed TOD time.
- Dependencies: device FSM wait states `DEV_STATE_CMFCHANGE` / `DEV_STATE_CMFUPDATE`, `cio_commit_config()`, `ccw_device` private `cmb` data and wait queues, CSS characteristics `ext_mb`.
- Integration role: device-level performance accounting surfaced in `/sys/.../cmf/*` and recoverable across reconnect/resume via `cmf_reenable()` / `cmf_reactivate()`.
- Risks: copying live measurement blocks can return `-EBUSY` if start is in progress; global basic-mode memory sizing is boot/module-parameter driven; enabling CMF takes an extra device reference that must unwind on failure.
- Study notes: `format` autodetect chooses extended blocks only if `css_general_characteristics.ext_mb` is present.
