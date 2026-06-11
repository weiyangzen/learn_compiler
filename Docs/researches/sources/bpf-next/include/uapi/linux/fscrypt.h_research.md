# Research: sources/bpf-next/include/uapi/linux/fscrypt.h

Source group: `group-003870-ac153c2a5a65`
Grouped report: `Docs/researches/groups/group-003870-ac153c2a5a65_research.md`

## `sources/bpf-next/include/uapi/linux/fscrypt.h`
- Purpose: fscrypt userspace API for encryption policies, key specification/add/remove/status ioctls, and legacy compatibility names.
- Important symbols: policy flags and modes, `fscrypt_policy_v1`/`v2`, `fscrypt_key_specifier`, provisioning/add/remove/status structs, and ioctls `FS_IOC_SET_ENCRYPTION_POLICY` through `FS_IOC_GET_ENCRYPTION_NONCE`.
- Dependencies/integration/risk: struct ABI uses tagged unions and variable-size payloads; v1 and v2 policies are intentionally different key-identification schemes. Risk is legacy/deprecated terminology and ioctl direction macros that look counterintuitive unless matched to existing ABI.
