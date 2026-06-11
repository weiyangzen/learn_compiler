# Research: sources/bpf-next/tools/include/uapi/linux/kvm.h

Source group: `group-004422-a89854e75da0`
Grouped report: `Docs/researches/groups/group-004422-a89854e75da0_research.md`

## `sources/bpf-next/tools/include/uapi/linux/kvm.h`
Purpose: the main `/dev/kvm` userspace ABI, covering VM/vCPU/device creation, run-state shared memory, exit reasons, capabilities, memory regions, routing, ioctls, statistics, and numerous arch hooks. Important symbols include `KVM_API_VERSION`, the core structs (`kvm_run`, memory region structs, irq/routing structs, device attr structs, stats structs, etc.), massive `KVM_CAP_*` and ioctl constant sets, and architecture-dispatch includes from `asm/kvm.h`; dependencies are `linux/const.h`, `types.h`, `compiler.h`, `ioctl.h`, and `asm/kvm.h`. Integration role: this is the central virtualization ABI, with `kvm_run` as the most critical shared-memory contract and many ioctl payloads versioned by capability discovery. Risks/study notes: the file is extremely ABI-sensitive, heavily conditional on architecture features, uses unions and fixed padding for forward compatibility, and several comments explicitly warn about TOCTOU and overlay/backward-compatibility constraints.
