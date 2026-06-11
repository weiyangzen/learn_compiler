# Research: sources/bpf-next/drivers/platform/x86/intel/speed_select_if/isst_if_mbox_msr.c

Source group: `group-003087-96f5bdb6b06e`
Grouped report: `Docs/researches/groups/group-003087-96f5bdb6b06e_research.md`

## `sources/bpf-next/drivers/platform/x86/intel/speed_select_if/isst_if_mbox_msr.c`
Implements the legacy Skylake-X mailbox backend over `MSR_OS_MAILBOX_*`, executing commands on the target CPU via `smp_call_function_single()` and registering PM resume replay through `isst_resume_common()`. It depends on the common frontend for command validation/registration and on CPU-model matching for enablement; study notes: retry counts are tiny and tuned to expected latency, so slow firmware may surface as transient `-EBUSY`/`-ENXIO`, and security policy is the common whitelist plus `CAP_SYS_ADMIN` on set requests.
