# Research: sources/bpf-next/fs/smb/client/cifs_ioctl.h

Source group: `group-003657-28d8fa5e6dc9`
Grouped report: `Docs/researches/groups/group-003657-28d8fa5e6dc9_research.md`

## `sources/bpf-next/fs/smb/client/cifs_ioctl.h`
- Purpose: UAPI-adjacent ioctl structure and opcode definitions for CIFS/SMB3 mounts.
- Important symbols/configuration: structs expose mount info, tcon info, snapshot enumeration, passthrough query/set/fsctl requests, encryption key dump formats, and notify request/reply payloads; ioctl numbers range from `CIFS_IOC_COPYCHUNK_FILE` through `CIFS_IOC_GET_TCON_INFO`, plus `CIFS_IOC_SHUTDOWN`.
- Dependencies: SMB constants like `SMB2_NTLMV2_SESSKEY_SIZE` and `SMB3_SIGN_KEY_SIZE`, and userspace/kernel ioctl encoding macros.
- Integration role: ABI contract between userspace tools and CIFS ioctl handlers elsewhere in the client.
- Risks: packed structs freeze layout and alignment; key-dump ioctls intentionally expose sensitive material; legacy fixed-size key dump does not cover newer wider ciphers, hence the newer variable-length full-key structure.
- Study notes: `smb3_full_key_debug_info` is an extensible “header + concatenated variable payload” ABI, so parsers must honor the returned length fields rather than assume fixed offsets.
