# Research: sources/bpf-next/drivers/gpu/drm/msm/msm_gpu.c

Source group: `group-001721-b580c0d6f210`
Grouped report: `Docs/researches/groups/group-001721-b580c0d6f210_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/msm_gpu.c`
- Purpose: core GPU runtime for power management, submission/retirement, hangcheck/recovery, crashstate capture, perf counter sampling, ringbuffer setup, and overall GPU object init/cleanup.
- Power path: `msm_gpu_pm_resume()` enables regulators/clocks/AXI, resumes devfreq, and marks HW reinit needed; suspend performs the reverse and increments `suspend_count`; `msm_gpu_hw_init()` lazily runs generation-specific `hw_init`.
- Submission/retirement: `msm_gpu_submit()` places a submit on a ring, increments active submit accounting, starts devfreq activity, and calls backend `submit`; `retire_submits()` / `retire_submit()` consume signaled `hw_fence`s, accumulate per-context elapsed time/cycles from ring memptr stats, drop BO refs, and idle runtime PM/devfreq when active work reaches zero.
- Fault handling: `recover_worker()` finds the offending submit, increments queue or VM fault counters, optionally marks VM_BIND VMs unusable, records a coredump-style crash state, advances fences to retire the hung job, calls backend recovery, then replays remaining submits while dropping jobs from unusable VMs.
- Crashstate capture: under `CONFIG_DEV_COREDUMP`, state includes kernel/module/time metadata, optional task info, VM logs, BO snapshots, and IOMMU page table walk data.
- Perf counters/devfreq support: `update_hw_cntrs()`, `update_sw_cntrs()`, and public start/stop/sample entry points support debugfs profiling and devfreq busyness accounting.
- Init/cleanup: `msm_gpu_init()` creates the worker thread, maps MMIO, requests IRQ, gets regulators/clocks, initializes devfreq, creates the GPU VM, allocates memptrs BO, and instantiates ringbuffers; cleanup tears all of that down.
- Risks/study notes: recovery logic mutates fence state to force retirement; crash capture and replay assume submit lists/ring state stay coherent under faults; PM sequencing must match hardware expectations closely.
