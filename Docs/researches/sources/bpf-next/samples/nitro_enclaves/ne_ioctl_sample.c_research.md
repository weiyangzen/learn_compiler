# Research: sources/bpf-next/samples/nitro_enclaves/ne_ioctl_sample.c

Source group: `group-004180-832f87db0780`
Grouped report: `Docs/researches/groups/group-004180-832f87db0780_research.md`

## `sources/bpf-next/samples/nitro_enclaves/ne_ioctl_sample.c`
- Purpose: end-to-end userspace sample for creating, provisioning, starting, and monitoring a Nitro Enclave VM via `/dev/nitro_enclaves`.
- Key symbols: `ne_create_vm`, `ne_alloc_user_mem_region`, `ne_load_enclave_image`, `ne_set_user_mem_region`, `ne_add_vcpu`, `ne_start_enclave`, and `ne_start_enclave_check_booted`; heartbeat logic uses AF_VSOCK CID 3/port 9000 to verify boot.
- Dependencies/integration: depends on `linux/nitro_enclaves.h`, hugepage-backed `mmap()`, enclave ioctls, `poll()`, `pthread`, and vsock APIs.
- Risks/study notes: assumes fixed topology defaults (`2` vCPUs, `256` regions of `2 MiB`); image loading uses GNU-style `void *` pointer arithmetic on mapped userspace addresses; the file is valuable as an ioctl-state-machine reference because it handles many explicit driver error codes.
