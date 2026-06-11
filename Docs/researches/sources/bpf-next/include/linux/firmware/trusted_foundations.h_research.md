# Research: sources/bpf-next/include/linux/firmware/trusted_foundations.h

Source group: `group-003757-5b5527aec2bd`
Grouped report: `Docs/researches/groups/group-003757-5b5527aec2bd_research.md`

## `sources/bpf-next/include/linux/firmware/trusted_foundations.h`
- Purpose: support header for NVIDIA/ARM Trusted Foundations secure monitor integration and degraded-mode fallback when support is absent.
- Important symbols/config:
  - Power mode constants `TF_PM_MODE_*`.
  - Platform data `struct trusted_foundations_platform_data`.
  - Enabled path exports registration/query functions under `CONFIG_TRUSTED_FOUNDATIONS`.
  - Disabled path provides inline fallbacks that log errors, disable SMP/CPU PM/L2X0 secure writes, and force polling idle behavior.
- Dependencies: OF, CPU/SMP, printk/bug, outer cache APIs.
- Integration role: early platform/firmware hookup for systems whose boot/suspend CPU control must go through Trusted Foundations.
- Risks: disabled-config fallback is intentionally invasive and mutates global behavior (`setup_max_cpus = 0`, `outer_cache.write_sec`), so simply including this on unsupported kernels changes system capability.
- Study notes: this header mixes API with policy-heavy fallback behavior; the `of_register_trusted_foundations()` path is especially important during boot.
