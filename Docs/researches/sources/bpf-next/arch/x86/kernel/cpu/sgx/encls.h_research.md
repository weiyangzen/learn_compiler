# Research: sources/bpf-next/arch/x86/kernel/cpu/sgx/encls.h

Source group: `group-000927-3e6c7456e045`
Grouped report: `Docs/researches/groups/group-000927-3e6c7456e045_research.md`

## `sources/bpf-next/arch/x86/kernel/cpu/sgx/encls.h`
- Purpose: inline-asm wrappers for privileged ENCLS leaves with kernel fault decoding.
- Important symbols: `ENCLS_TRAPNR`, `ENCLS_WARN`, `encls_faulted()`, `encls_failed()`, macro families `__encls_ret_N` / `__encls_N`, and wrappers like `__ecreate()`, `__eadd()`, `__einit()`, `__eldu()`, `__ewb()`, `__emodpr()`, `__eaug()`.
- Dependencies/integration: used everywhere SGX code enters hardware; exception tables convert faults into encoded return values instead of crashing the kernel.
- Risks/study notes: register constraints and fault semantics are part of the ABI here; some leaves return SGX status codes, others only fault-or-succeed, and callers must use the right helper and error test.
