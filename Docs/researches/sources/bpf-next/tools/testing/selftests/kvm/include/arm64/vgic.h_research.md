# Research: sources/bpf-next/tools/testing/selftests/kvm/include/arm64/vgic.h

Source group: `group-004624-c88fdef67128`
Grouped report: `Docs/researches/groups/group-004624-c88fdef67128_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/include/arm64/vgic.h`
- Purpose: host-side VGIC/VGIC-ITS test interface, with redistributor-region attribute packing (`REDIST_REGION_ATTR_ADDR`) and helpers to set up v3, assert lines, and write pending/active bits.
- Dependencies/integration: uses `linux/kvm.h` plus `kvm_util.h`; intended for tests that need in-kernel interrupt-controller setup before driving IRQ injection APIs. Risk/study: the attribute macro hardcodes bit placement, so any ABI mismatch shows up as silent device-attribute failures rather than type errors.
