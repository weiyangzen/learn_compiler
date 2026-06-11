# Research: sources/bpf-next/arch/s390/include/uapi/asm/zcrypt.h

Source group: `group-000867-903049a48928`
Grouped report: `Docs/researches/groups/group-000867-903049a48928_research.md`

## `sources/bpf-next/arch/s390/include/uapi/asm/zcrypt.h`
- Large UAPI for s390 crypto adapters: defines RSA request structs, CCA/EP11 request blocks (`CPRBX`, `ica_xcRB`, `ep11_cprb`, `ep11_urb`), device-status matrices, selector constants, and current plus deprecated ioctl numbers.
- ABI sensitivity is very high: many structs embed userspace pointers, reserved padding, bitfields, and packed layouts, and comments explicitly note big-endian fields in CPRBX. Integration spans RSA offload, arbitrary CPRB submission, EP11 requests, and device-status querying; deprecated aliases remain for compatibility and should be treated as frozen.
