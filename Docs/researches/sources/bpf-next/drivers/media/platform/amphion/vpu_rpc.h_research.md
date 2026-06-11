# Research: sources/bpf-next/drivers/media/platform/amphion/vpu_rpc.h

Source group: `group-002181-d1225ccabe87`
Grouped report: `Docs/researches/groups/group-002181-d1225ccabe87_research.md`

## `sources/bpf-next/drivers/media/platform/amphion/vpu_rpc.h`
Defines the Amphion VPU RPC ABI surface between generic core/instance code and firmware-specific backends. Key symbols are `struct vpu_shared_addr`, `struct vpu_rpc_event`, and the `struct vpu_iface_ops` vtable, which centralizes boot, RPC buffer setup, stream-buffer management, parameter programming, and message packing/unpacking. Integration is via helpers like `vpu_core_get_iface()` / `vpu_inst_get_iface()` plus many inline wrappers that provide default behavior and argument validation. Risks: the header bakes in a 32-bit-ish shared-memory model (`u32` pointers in descriptors, `UINT_MAX` checks, `get_ptr` patterns in implementations), so address-width mismatches and firmware ABI drift are the main things to study.
