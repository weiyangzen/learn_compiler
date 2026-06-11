# Research: sources/bpf-next/arch/powerpc/platforms/pseries/kexec.c

Source group: `group-000850-6586aa10b45d`
Grouped report: `Docs/researches/groups/group-000850-6586aa10b45d_research.md`

## `sources/bpf-next/arch/powerpc/platforms/pseries/kexec.c`
- Purpose: tears down per-CPU pSeries/SPAPR state during kexec or crash shutdown.
- Important symbols/config: `pseries_kexec_cpu_down(int crash_shutdown, int secondary)`, with SPLPAR deregistration guarded by `FW_FEATURE_SPLPAR`; interrupt teardown chooses XIVE (`xive_teardown_cpu()`, `xive_shutdown()`) or XICS (`xics_kexec_teardown_cpu()`).
- Dependencies: VPA/DTL/SLB-shadow hypervisor unregister helpers, CPU ID helpers, interrupt-controller backends.
- Integration role: called from the platform kexec path to stop hypervisor-managed CPU metadata before handing off to the next kernel.
- Risks: crash path intentionally skips hypervisor unregister calls, so stale hypervisor-side registrations may persist; teardown ordering differs for boot CPU vs secondary CPUs.
- Study notes: the function is deliberately narrow: deregister SPLPAR bookkeeping first, then shut down the active interrupt virtualization backend.
