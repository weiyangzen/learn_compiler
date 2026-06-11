# Research: sources/bpf-next/tools/testing/selftests/kvm/lib/arm64/gic_private.h

Source group: `group-004625-3dbd4a191f23`
Grouped report: `Docs/researches/groups/group-004625-3dbd4a191f23_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/lib/arm64/gic_private.h`
- Purpose: private interface shared by ARM GIC library implementation files.
- Key symbols: `struct gic_common_ops` defines the guest-side ABI for init, CPU init, IRQ enable/disable, IAR/EOIR/DIR operations, priority/group/config, and pending/active state helpers; `extern const struct gic_common_ops gicv3_ops`.
- Integration role: `gic.c` uses this as the dispatch table contract, and `gic_v3.c` provides the concrete implementation.
- Study notes/risk: this header effectively defines the minimum surface any future GIC backend must satisfy; function-pointer completeness matters because all public wrappers assume every slot exists.
