# Research: sources/bpf-next/drivers/hwspinlock/omap_hwspinlock.c

Source group: `group-001900-f9823a0e8e74`
Grouped report: `Docs/researches/groups/group-001900-f9823a0e8e74_research.md`

## `sources/bpf-next/drivers/hwspinlock/omap_hwspinlock.c`
OMAP/K3-style MMIO backend for the hwspinlock core. It discovers lock count from `SYSSTATUS`, maps each lock register into `bank->lock[i].priv`, and provides simple read-for-lock/write-zero-for-unlock ops plus a short `ndelay()` relax hook. Dependencies are platform MMIO, runtime PM, OF matching, and the generic hwspinlock registration API. Main study point is that the driver registers at `postcore_initcall()` so early board code can reserve locks; lock acquisition is register-read based and assumes the block clock is runtime-managed by the core’s request/free lifecycle.
