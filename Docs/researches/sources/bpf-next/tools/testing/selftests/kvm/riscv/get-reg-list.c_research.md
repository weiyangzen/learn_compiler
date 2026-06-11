# Research: sources/bpf-next/tools/testing/selftests/kvm/riscv/get-reg-list.c

Source group: `group-004627-2608c4c4fd28`
Grouped report: `Docs/researches/groups/group-004627-2608c4c4fd28_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/riscv/get-reg-list.c`
- Purpose: RISC-V `KVM_GET_REG_LIST` regression data/model file; it defines the “blessed” register sets, feature-specific sublists, and helper callbacks used to normalize host-dependent register visibility.
- Key pieces: `filter_reg()` hides ISA/SBI extension registers and conditionally hides AIA CSRs; `finalize_vcpu()` disables default extensions, records non-disableable ISA bits in `isa_ext_cant_disable[]`, and re-enables per-sublist features; `override_vector_reg_size()` rewrites vector register IDs at runtime from `vlenb`; `print_reg()` plus the many `*_id_to_str()` helpers decode opaque reg IDs for diagnostics.
- Dependencies / risks / notes: heavily coupled to KVM RISC-V UAPI macros from `processor.h` and selftest helpers from `kvm_util.h`; the long static tables (`base_regs`, `*_regs`, macro-generated `config_*`) will drift as new registers/extensions land; study `vcpu_configs[]` and the macro families first, because that array is the file’s effective manifest.
