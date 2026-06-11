# Research: sources/bpf-next/tools/testing/selftests/kvm/include/x86/evmcs.h

Source group: `group-004624-c88fdef67128`
Grouped report: `Docs/researches/groups/group-004624-c88fdef67128_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/include/x86/evmcs.h`
- Purpose: Hyper-V enlightened VMCS ABI mirror plus a large software `vmread`/`vmwrite` switchboard, EVMCS enable/load helpers, and EVMCS-backed `vmlaunch`/`vmresume`.
- Dependencies/integration: includes `hyperv.h` and `vmx.h`; when `enable_evmcs` is set, the generic VMX helpers route through this structure instead of hardware VMCS instructions.
- Risks/study: the field-to-encoding switch tables are manual and extensive, so drift between `struct hv_enlightened_vmcs`, VMCS encodings, and clean-field bookkeeping is the biggest maintenance risk. The `#define u16 u16`/`u32`/`u64` lines are compatibility artifacts, not useful abstractions.
