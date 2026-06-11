# Research: sources/bpf-next/fs/ext4/crypto.c

Source group: `group-003567-95a956d15d07`
Grouped report: `Docs/researches/groups/group-003567-95a956d15d07_research.md`

## `sources/bpf-next/fs/ext4/crypto.c`
- Purpose and integration: ext4’s fscrypt adapter layer for filename handling, encryption context xattrs, dummy policies, and password-salt ioctl support.
- Important symbols/config: `ext4_fname_setup_filename()` / `ext4_fname_prepare_lookup()` translate fscrypt names into ext4’s `ext4_filename`; `ext4_ioctl_get_encryption_pwsalt()` lazily initializes `s_encrypt_pw_salt` in the superblock under journal protection; `ext4_get_context()` / `ext4_set_context()` read and write the encryption context xattr; `ext4_cryptops` publishes ext4’s fscrypt operations table.
- Risks and study notes: `ext4_set_context()` has several policy constraints: root directory encryption forbidden, DAX restrictions, inline-data conversion before enabling encryption, and two distinct transaction modes depending on whether a journal handle is already supplied. It is a good entry point for ext4 xattr+journal+fscrypt interaction.
