# Research: sources/bpf-next/arch/x86/include/asm/sgx.h

Source group: `group-000917-9fcdd6575a3e`
Grouped report: `Docs/researches/groups/group-000917-9fcdd6575a3e_research.md`

## `sources/bpf-next/arch/x86/include/asm/sgx.h`
- Intel SGX architecture/software header. Defines CPUID constants, ENCLS leaf IDs, SGX architectural structs (`sgx_secs`, `sgx_tcs`, `sgx_secinfo`, `sgx_pcmd`, `sgx_sigstruct`), return codes, and a few Linux-facing helper declarations.
- Integration is enclave management and KVM virtualization support. Risks: most structs are hardware-defined, packed, alignment-sensitive, and partially reserved; comments explicitly separate architectural from software definitions, which is useful when studying what can vs cannot be changed.
