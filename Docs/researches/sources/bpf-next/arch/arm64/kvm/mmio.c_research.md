# Research: sources/bpf-next/arch/arm64/kvm/mmio.c

Source group: `group-000738-71a774e448f6`
Grouped report: `Docs/researches/groups/group-000738-71a774e448f6_research.md`

## `sources/bpf-next/arch/arm64/kvm/mmio.c`
- Purpose: MMIO data packing/unpacking plus stage-2 data-abort handling for in-kernel or userspace-emulated MMIO.
- Important symbols: `kvm_mmio_write_buf()` / `kvm_mmio_read_buf()` convert register-sized scalar data to/from byte buffers; `io_mem_abort()` decodes a guest data abort and routes it to in-kernel IO bus emulation or to userspace; `kvm_handle_mmio_return()` completes load emulation on return.
- Behavior: handles invalid-syndrome (`NISV`) exits, special `LD64B/ST64B*` forwarding, read/write decoding from ESR, sign-extension for narrow loads, guest/host endianness conversion via `vcpu_data_guest_to_host()` / `vcpu_data_host_to_guest()`, and PC advance on completion.
- Dependencies: KVM trap decode helpers, KVM IO bus APIs, run-struct exit ABI (`KVM_EXIT_MMIO`, `KVM_EXIT_ARM_NISV`, `KVM_EXIT_ARM_LDST64B`), and tracepoints.
- Integration role: sits between stage-2 abort handling in `mmu.c` and device models/userspace. It is the standard ARM64 MMIO exit/emulation bridge.
- Risks: correctness depends on exact syndrome interpretation, especially sign extension and width handling. Protected-VM invalid-syndrome faults bypass userspace and inject SEA directly.
- Study notes: read `io_mem_abort()` as the main control flow; the buffer helpers are intentionally small and architecture-agnostic.
