# Research: sources/bpf-next/include/uapi/linux/cciss_defs.h

Source group: `group-003867-5f56a603ebe5`
Grouped report: `Docs/researches/groups/group-003867-5f56a603ebe5_research.md`

## `sources/bpf-next/include/uapi/linux/cciss_defs.h`
Defines the binary command/response structures for the legacy HP/Compaq Smart Array CISS/cciss interface. Key content includes command status codes, transfer direction and task attribute constants, packed/bitfield-heavy address and request types (`SCSI3Addr_struct`, `PhysDevAddr_struct`, `LUNAddr_struct`, `RequestBlock_struct`, `ErrorInfo_struct`), and ABI typedefs like `BYTE`, `WORD`, and `DWORD`. It depends on `linux/types.h` and uses `#pragma pack(1)`, so it is explicitly binary-tooling sensitive. Risks are high for portability: bitfield ordering, packed unions, and `#pragma pack` semantics can vary across compilers/toolchains, so consumers need to match the kernel ABI model precisely.
