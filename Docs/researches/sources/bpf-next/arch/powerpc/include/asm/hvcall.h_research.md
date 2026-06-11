# Research: sources/bpf-next/arch/powerpc/include/asm/hvcall.h

Source group: `group-000812-1943efdbb649`
Grouped report: `Docs/researches/groups/group-000812-1943efdbb649_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/hvcall.h`
- Purpose: main PowerPC hypervisor-call ABI header for pSeries and related facilities.
- Important symbols: hypervisor status codes `H_*`, long-busy range and `H_IS_LONG_BUSY()`, many flag bit definitions, enormous opcode list `H_*`, helper prototypes `plpar_hcall*()`, tracing hooks, MPP data structs, nested guest ABI `struct hv_guest_state` with `HV_GUEST_STATE_VERSION`, GPCI request structs, `get_longbusy_msecs()`.
- Dependencies/integration: central dependency for plpar wrappers, hcall tracing, nested HV/KVM, guest state interfaces, SCM/PKS/interrupt controller features, and performance counter hcalls.
- Risks/study notes: this file is ABI-critical. `struct hv_guest_state` explicitly requires append-only growth with versioned size calculation. Many flags encode bit numbers from MSB downward, so mistakes in shifts are costly.
