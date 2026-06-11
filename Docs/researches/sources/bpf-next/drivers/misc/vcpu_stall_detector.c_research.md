# Research: sources/bpf-next/drivers/misc/vcpu_stall_detector.c

Source group: `group-002311-34176466022f`
Grouped report: `Docs/researches/groups/group-002311-34176466022f_research.md`

## `sources/bpf-next/drivers/misc/vcpu_stall_detector.c`
- Purpose: per-vCPU watchdog for virtual environments, periodically reloading a memory-mapped countdown register and panicking if a PPI signals stall detection.
- Important symbols: global config `vcpu_stall_config`, per-CPU state `struct vcpu_stall_priv`, timer callback `vcpu_stall_detect_timer_fn()`, CPU hotplug hooks `start_stall_detector_cpu()` / `stop_stall_detector_cpu()`.
- Core flow: probe maps the MMIO block, reads optional DT properties `clock-frequency` and `timeout-sec`, optionally requests a per-CPU IRQ, then installs CPUHP callbacks. Online CPUs program clock/ticks, enable the detector, and start an hrtimer that reloads the counter at half-timeout intervals.
- Dependencies: platform device/MMIO, per-CPU allocation, hrtimer, CPU hotplug, optional per-CPU IRQ, DT properties.
- Integration role: watchdog-like infrastructure intended for a virtual platform compatible with `"qemu,vcpu-stall-detector"`.
- Risks: IRQ handler unconditionally `panic()`s, so any spurious or misconfigured interrupt is fatal by design. The code uses a single global config for all CPUs/devices, so it assumes only one relevant instance.
- Study notes: the hardware contract is simple: one MMIO register block per vCPU slot, indexed by CPU ID, with software periodically refreshing `LOAD_CNT`.
