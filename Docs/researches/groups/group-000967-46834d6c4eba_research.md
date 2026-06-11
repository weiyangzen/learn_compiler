## `sources/bpf-next/block/partitions/ibm.c`
IBM DASD partition parser for `VOL1`, `LNX1`, and `CMS1` labels: `ibm_partition()` gets geometry plus optional `dasd_biodasdinfo`, `find_label()` probes label locations, and the type-specific helpers convert VTOC/CMS metadata into `put_partition()` calls after EBCDIC-to-ASCII conversion. Dependencies are DASD/VTOC headers, `check.h`, and block-geometry callbacks; risks are CHH/blocksize math (`cchh2blk()`, `cchhb2blk()`), format-specific fallback behavior for unlabeled LDL disks, and size inference when geometry and real sector count disagree; study `find_label()` and the three `find_*_partitions()` flows.

## `sources/bpf-next/block/partitions/karma.c`
Minimal Rio Karma parser: it reads sector 0 into a packed local `disklabel`, checks `KARMA_LABEL_MAGIC`, and exposes up to two partitions whose `p_fstype` is `0x4d` and whose size is nonzero. Integration is only through `read_part_sector()`/`put_partition()` from `check.h`; risks are narrow format assumptions, hardcoded two-entry handling, and no deeper sanity checks beyond magic/type/size.

## `sources/bpf-next/block/partitions/ldm.c`
Core Windows LDM dynamic-disk parser: it validates an MBR with type `0x42`, parses `PRIVHEAD`, `TOCBLOCK`, and `VMDB`, decodes variable-length `VBLK` records into typed lists, reassembles fragmented records, and finally creates partitions belonging to the current disk. Dependencies are `ldm.h`, UUID/list helpers, MSDOS partition definitions, and the generic partition I/O helpers; major risks are manual offset arithmetic in `ldm_relative()`, many version/layout assumptions, partial tolerance of inconsistent backups (`FIXME` cases), and fixed-size tokenization of fragmented VBLKs; study the validation chain (`ldm_validate_*`), `ldm_parse_vblk()`, and fragment commit logic.

## `sources/bpf-next/block/partitions/ldm.h`
Header for the LDM parser defining on-disk magic values, VBLK type/flag constants, fixed offsets within the LDM database, and the in-memory structs (`privhead`, `tocblock`, `vmdb`, `vblk`, `ldmdb`) that `ldm.c` fills. It is effectively the format contract for the parser, so the main risks are fixed-size/endian assumptions and tight coupling between these constants and the byte-offset parsing code in `ldm.c`; study this first before reading any `ldm_parse_*()` function.

## `sources/bpf-next/block/partitions/mac.c`
Apple partition-map parser: it validates the driver descriptor, enforces a power-of-two block size, reads the partition map entries, and emits partitions while tagging `Linux_RAID` entries with `ADDPART_FLAG_RAID`. Under `CONFIG_PPC_PMAC` it also scores bootable partitions for PowerMac boot heuristics via `note_bootable_part()`; risks are unusual sector/block alignment cases, reliance on map-count sanity, and platform-specific boot scoring logic mixed into generic parsing.

## `sources/bpf-next/block/partitions/mac.h`
Mac partition-map layout header containing the on-disk structures and constants (`MAC_PARTITION_MAGIC`, `MAC_DRIVER_MAGIC`, `MAC_STATUS_BOOTABLE`, `APPLE_AUX_TYPE`) used by `mac.c`. Its integration role is purely declarative, but it is ABI-relevant because field sizes/order must match the on-disk format exactly; study it alongside the sector/block offset math in `mac.c`.

## `sources/bpf-next/block/partitions/msdos.c`
Primary MBR/EBR parser for DOS-style disks: it validates the `0x55aa` signature, distinguishes FAT boot sectors from partitioned disks, skips GPT protective MBRs, creates primary and extended partitions, and optionally descends into BSD, Solaris, UnixWare, Minix, and AIX-related subformats. Important symbols are `parse_extended()`, `set_info()`, the subtype table, and helpers for unaligned LE reads; risks are loop/size heuristics in extended-chain walking, many legacy-format exceptions, sector-size scaling on non-512 logical sectors, and permissive fallback behavior around boot indicators and embedded sublabels; study this as the central partition parser.

## `sources/bpf-next/block/partitions/of.c`
Open Firmware fixed-partition parser: it looks for a device-tree node compatible with `"fixed-partitions"`, validates each child `reg` property against address/size cell counts and 512-byte sector alignment, then adds partitions with optional read-only flags and labels. Dependencies are OF APIs and `check.h`; risks are all-or-nothing failure on the first invalid child, dependence on device-tree cell conventions, and name sourcing from `label`/`name` only.

## `sources/bpf-next/block/partitions/osf.c`
OSF/1 disklabel parser that reads sector 0, interprets a label at byte offset 64, verifies both magic fields, and exposes up to `MAX_OSF_PARTITIONS` entries with nonzero `p_size`. It is intentionally simple; risks are minimal validation beyond the dual magic check and direct trust in the partition count/offsets from the label.

## `sources/bpf-next/block/partitions/sgi.c`
SGI disklabel parser: it checks `SGI_LABEL_MAGIC`, verifies the checksum by summing all label words to zero, and emits up to 16 partitions, marking type `0xfd` as RAID. Integration is straightforward through `check.h`; risks are sparse bounds checking, no `state->limit` guard in the loop, and reliance on historical assumptions noted in the comment about Linux minor counts.

## `sources/bpf-next/block/partitions/sun.c`
Sun disklabel parser validating `SUN_LABEL_MAGIC` and the XOR checksum, optionally using the embedded VTOC if its sanity/version/partition-count checks pass, and translating cylinder-based starts via `ntrks * nsect`. Important configuration is the VTOC-aware flag handling for RAID and whole-disk entries; risks are limited range validation, fallback to non-VTOC behavior when fields are zeroed, and dependence on cylinder geometry being trustworthy.

## `sources/bpf-next/block/partitions/sysv68.c`
Motorola SysV68 slice parser: it looks for the `"MOTOROLA"` volume signature in sector 0, follows `ios_slcblk` to the slice table, skips the final whole-disk slice, and emits the remaining slices while logging names like `sN`. Dependencies are only the raw on-disk structs defined locally and `check.h`; risks are thin validation of the slice-table location/count and implicit assumptions about how 256-byte structures are packed into 512-byte sector reads.

## `sources/bpf-next/block/partitions/ultrix.c`
Ultrix parser that reads a disklabel placed at the end of the 16 KiB bootstrap area, checks `PT_MAGIC` and `PT_VALID`, and creates up to eight partitions from `pt_part[]`. It is small and legacy-specific; risks are native-endian struct interpretation and the absence of partition-count or `state->limit` validation.

## `sources/bpf-next/block/sed-opal.c`
Large TCG Opal SED implementation covering discovery, session establishment, command/response encoding, token parsing, keyring-backed secret retrieval, suspend/resume unlock caching, and `sed_ioctl()` dispatch for the userspace ABI. Key symbols are `struct opal_dev`, the static `opaluid`/`opalmethod` tables, `execute_steps()`, `response_parse()`, `cmd_start()`/`cmd_finalize()`, `init_opal_dev()`, `opal_unlock_from_suspend()`, and the many step arrays that model protocol transactions; dependencies include `uapi/linux/sed-opal.h`, `opal_proto.h`, keyring APIs, `copy_{to,from}_user`, and a transport callback `sec_send_recv`; risks are fixed buffer/token limits (`IO_BUFFER_LENGTH`, `MAX_TOKS`), extensive hand-rolled binary parsing/building, stateful reuse of `prev_data`/saved unlock keys, and protocol branches where controller-side session teardown is assumed; study the discovery path first, then the token codec, then one ioctl flow such as lock/unlock or revert.

## `sources/bpf-next/block/t10-pi.c`
Block-layer integrity engine for T10 PI and extended CRC64 PI: it walks bio data and integrity payloads in lockstep, computes guard tags, verifies or generates tuples, and remaps reference tags when requests are prepared/completed against device LBAs. Important symbols are `struct blk_integrity_iter`, `blk_integrity_interval()`, `bio_integrity_generate()`, `bio_integrity_verify()`, and the remap helpers; dependencies are `blk-integrity`, CRC/IP checksum helpers, bio/bvec iterators, and metadata layout from `struct blk_integrity`; risks are scattered handling of split tuples across segments, csum-type-specific endian rules, and subtle `pi_offset`/`BIP_MAPPED_INTEGRITY` behavior; study the iterator lifecycle and tuple remap helpers together.

## `sources/bpf-next/certs/Kconfig`
Kconfig menu for kernel certificate/key infrastructure: it controls module-signing key source and type, builtin and secondary trusted keyrings, blacklist/revocation support, extra certificate reservation, and OpenSSL feature probing for ML-DSA. Its integration role is policy and build-time wiring for the `certs/` subtree; risks are strong config interdependencies, toolchain/version gating (`OPENSSL_SUPPORTS_ML_DSA`), and security posture changes caused by enabling broader trust-loading paths.

## `sources/bpf-next/certs/Makefile`
Build rules for generating blacklist hash lists, extracting DER cert blobs, auto-generating module-signing keys, and compiling the various certificate binary blobs used by assembly stubs. Important pieces are the `check_and_copy_blacklist_hash_list` rule, `extract-cert` host tool usage, the conditional `signing_key.pem` generation path, and PKCS#11 URI handling; risks are build-environment sensitivity (OpenSSL/libcrypto/pkg-config), generated-file coupling, and silent behavior differences depending on whether the module-signing key path is left at its default.

## `sources/bpf-next/certs/blacklist.c`
Implements the blacklist key type and keyring, validates hash descriptions (`tbs:`/`bin:` plus lowercase hex), loads built-in blacklisted hashes, optionally supports signed runtime updates, and integrates revocation certificates into the same keyring. Important symbols are `key_type_blacklist`, `mark_hash_blacklisted()`, `is_hash_blacklisted()`, `add_key_to_revocation_list()`, and `blacklist_init()`; dependencies are kernel keyrings, PKCS#7 verification, `blacklist_hashes[]`, and optional X.509/PKCS7 loaders; risks are deliberate `panic()` on initialization failure, the choice to keep the hash in the key description rather than payload, and security-policy differences when `CONFIG_SYSTEM_BLACKLIST_AUTH_UPDATE` is enabled; study the description vetting rules first.

## `sources/bpf-next/certs/blacklist.h`
Tiny shared header exposing the generated `blacklist_hashes[]` array and pulling in PKCS#7/kernel error declarations needed by blacklist consumers. It has no logic, but it is the only interface tying generated blacklist data to `blacklist.c`.

## `sources/bpf-next/certs/blacklist_hashes.c`
Wrapper translation unit that materializes `blacklist_hashes[]` by including the generated `blacklist_hash_list` file. Its integration role is purely build-time data plumbing; the main risk is that correctness depends entirely on the generator and AWK validator producing a NULL-terminated initializer list.

## `sources/bpf-next/certs/check-blacklist-hashes.awk`
Pre-build validator for `CONFIG_SYSTEM_BLACKLIST_HASH_LIST`: it treats the input as comma-separated quoted strings and enforces the `tbs|bin` prefix, lowercase hex encoding, max length 128, and even digit count. It integrates directly with the `Makefile` generation rule; risks are intentionally strict regex parsing and the assumption that commas only delimit entries.

## `sources/bpf-next/certs/extract-cert.c`
Host utility that extracts X.509 certificates in DER form from either PEM files or PKCS#11 URIs, supporting OpenSSL 3 providers or legacy PKCS#11 engines depending on build environment. Important symbols are `write_cert()`, `load_cert_pkcs11()`, and `main()`’s PEM loop; dependencies are OpenSSL BIO/PEM/STORE APIs plus local `ssl-common.h`; risks are version-specific OpenSSL code paths, environment-variable PIN handling for the engine backend, and the PEM read loop’s reliance on `PEM_R_NO_START_LINE` as the normal termination signal.

## `sources/bpf-next/certs/revocation_certificates.S`
Assembly container that exposes the generated `certs/x509_revocation_list` blob and its size as linkable symbols in init rodata. It integrates with late revocation-list loading in `blacklist.c`; the only real risk is keeping symbol size/layout consistent across 32-bit and 64-bit builds.

## `sources/bpf-next/certs/system_certificates.S`
Assembly container for the built-in module-signing cert, extra trusted cert list, optional reserved extra-cert area, and exported size symbols (`system_certificate_list_size`, `module_cert_size`). It is the binary bridge between build-generated cert blobs and runtime keyring loading in `system_keyring.c`; risks are fixed reserved-space sizing for `CONFIG_SYSTEM_EXTRA_CERTIFICATE` and hard dependence on generated files existing.

## `sources/bpf-next/certs/system_keyring.c`
Initializes builtin/secondary/machine/platform trusted keyrings, defines restriction callbacks for certificate admission, loads compiled-in certificate blobs, and provides PKCS#7 signature verification entry points for system data. Important symbols are `restrict_link_by_*`, `system_trusted_keyring_init()`, `load_module_cert()`, `load_system_certificate_list()`, `verify_pkcs7_message_sig()`, and `verify_pkcs7_signature()`; dependencies are keyring/asymmetric/X.509/PKCS#7 subsystems plus config-controlled machine/platform keyrings; risks are fail-hard initialization via `panic()`, nuanced trust-source selection through special sentinel values, and revocation handling that must stay aligned with `blacklist.c`; study the restriction functions before the verification helpers.

## `sources/bpf-next/crypto/842.c`
Small crypto-API wrapper registering the software 842 compressor as an `scomp` algorithm named `842`/`842-scomp`, with per-stream workspace allocation sized by `SW842_MEM_COMPRESS`. Dependencies are `crypto/internal/scompress.h` and the reference `sw842_compress()`/`sw842_decompress()` implementation from `linux/sw842.h`; risks are mostly performance and memory-footprint related, since the comment explicitly warns this software path is much slower than hardware-backed 842 support.
