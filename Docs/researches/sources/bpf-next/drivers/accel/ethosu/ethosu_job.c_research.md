# Research: sources/bpf-next/drivers/accel/ethosu/ethosu_job.c

Source group: `group-000977-057a1d9d1ad2`
Grouped report: `Docs/researches/groups/group-000977-057a1d9d1ad2_research.md`

## `sources/bpf-next/drivers/accel/ethosu/ethosu_job.c`
- Purpose: Ethos-U scheduler, IRQ completion, timeout/reset handling, and submit ioctl implementation.
- Key symbols/config: `ethosu_job_hw_submit()`, fence ops, reservation/dependency helpers, `ethosu_job_push()`, scheduler backend ops, IRQ handlers, `ethosu_job_timedout()`, and `ethosu_ioctl_submit*()`.
- Dependencies/integration: consumes validated cmdstream metadata from GEM, uses DRM scheduler for serialization, runtime PM for power residency, and device registers to program region bases and queue base.
- Risks/study notes: timeout recovery force-suspends/resumes the device and restarts the scheduler; submit path rejects region-2 BOs when SRAM is requested; dependency direction comes from `output_region[]`, so validator mistakes become synchronization bugs.
