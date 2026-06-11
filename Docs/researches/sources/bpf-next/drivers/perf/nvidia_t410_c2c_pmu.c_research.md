# Research: sources/bpf-next/drivers/perf/nvidia_t410_c2c_pmu.c

Source group: `group-002971-cd1ff72d8375`
Grouped report: `Docs/researches/groups/group-002971-cd1ff72d8375_research.md`

## `sources/bpf-next/drivers/perf/nvidia_t410_c2c_pmu.c`
- Purpose: NVIDIA Tegra410 C2C PMU driver for NVLINK/NVCLINK/NVDLINK fabrics, with peer-instance filtering and per-socket CPU ownership.
- Important symbols: `struct nv_c2c_pmu_data`, `struct nv_c2c_pmu`, `peer_insts[][]`, `get_filter_mask()`, `read_reg64_hilohi()`, and the per-peer attribute-group selection logic.
- Configuration surface: `format/` always exposes `event`; GPU-connected PMUs also expose `gpu_mask` in `config1`. sysfs includes `events/`, `identifier`, `peer`, `cpumask`, and `associated_cpus`.
- Dependencies: ACPI HID/UID, platform resources for one MMIO region per instance plus a broadcast region, NUMA/socket mapping via `cpu_to_node()`, and perf hotplug callbacks.
- Integration role: probe determines fabric type from ACPI match data, infers socket from ACPI UID, discovers whether the peer side is CPU/GPU/CXLMEM from firmware properties, maps all instances, and registers one PMU per socket/fabric.
- Counter model: cycle counts come from one instance because clocks are shared; all other events sum across instance bitmaps derived from `config1` or the default peer mask.
- Risk: `nv_c2c_pmu_start()` does not snapshot `prev_count`, so a newly started event can report counts accumulated before it was enabled unless the PMU was globally reset at the same moment.
- Risk: there is no per-event hardware programming beyond logical slot tracking; all counters are enabled/disabled globally, so event lifetime and counter lifetime are only loosely coupled.
- Study notes: `nv_c2c_pmu_init_filter()` is the key firmware-to-user ABI bridge; it decides both which sysfs groups exist and how `config1` masks are interpreted.
