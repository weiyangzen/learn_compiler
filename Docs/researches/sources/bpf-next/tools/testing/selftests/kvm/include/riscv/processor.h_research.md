# Research: sources/bpf-next/tools/testing/selftests/kvm/include/riscv/processor.h

Source group: `group-004624-c88fdef67128`
Grouped report: `Docs/researches/groups/group-004624-c88fdef67128_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/include/riscv/processor.h`
- Purpose: RISC-V processor helper header covering KVM one-reg ID builders, instruction-field decoding macros, ISA/SBI extension checks, trap-frame layout, vector/exception handler setup, page-table bit encodings, and interrupt masking.
- Dependencies/integration: builds on `asm/csr.h`, VDSO helpers, and `kvm_util.h`; host tests use it for one-reg addressing, guest tests for trap and page-table manipulation. Risk/study: register-ID composition is KVM-ABI-facing, so subtype/index/size packing must match kernel expectations exactly.
