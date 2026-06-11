# Research: sources/bpf-next/fs/ecryptfs/keystore.c

Source group: `group-003562-6a4e9e358027`
Grouped report: `Docs/researches/groups/group-003562-6a4e9e358027_research.md`

## `sources/bpf-next/fs/ecryptfs/keystore.c`
- Purpose: packet-format parsing/writing and key-management logic for FEKs/FNEKs and auth tokens, including interaction with kernel keyrings and optional userspace daemon requests.
- Important symbols/configuration: packet length codecs (`ecryptfs_parse_packet_length`, `ecryptfs_write_packet_length`), tag handlers for RFC2440-inspired packets (`parse/write_tag_1/3/11/64/66`, `parse_tag_65/67`, `write/parse_tag_70`), auth-token lookup/validation helpers, session-key decrypt/encrypt paths for passphrase and public-key tokens, and packet-set orchestration in `ecryptfs_parse_packet_set()` / `ecryptfs_generate_key_packet_set()`.
- Dependencies: kernel key APIs, encrypted/user key payload accessors from the shared header, skcipher API, MD5, messaging hooks (`ecryptfs_send_message`, `ecryptfs_wait_for_response`) when PKI flows require userspace, and crypto context cache helpers.
- Integration role: this is the serialization and key-resolution layer underneath `crypto.c`. Header metadata embeds packet sets from here; metadata reads parse those packets here to recover FEKs; filename encryption uses tag-70 helpers from here.
- Risks: security and compatibility are tightly bound to legacy RFC2440-style formats and MD5-based derivations; several routines handle sensitive material and only partially zero/free buffers; packet parsing is boundary-sensitive and returns generic `-EIO`/`-EINVAL` on many malformed cases; passphrase path assumes S2K ID 3 and MD5 only.
- Study notes: `ecryptfs_parse_packet_set()` is the key control-flow function for file open/read: it parses header packets, searches available auth tokens, tries candidates until one decrypts the FEK, then computes the root IV and initializes the file cipher context.
