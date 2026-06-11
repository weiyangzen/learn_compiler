# Research: sources/bpf-next/certs/system_certificates.S

Source group: `group-000967-46834d6c4eba`
Grouped report: `Docs/researches/groups/group-000967-46834d6c4eba_research.md`

## `sources/bpf-next/certs/system_certificates.S`
Assembly container for the built-in module-signing cert, extra trusted cert list, optional reserved extra-cert area, and exported size symbols (`system_certificate_list_size`, `module_cert_size`). It is the binary bridge between build-generated cert blobs and runtime keyring loading in `system_keyring.c`; risks are fixed reserved-space sizing for `CONFIG_SYSTEM_EXTRA_CERTIFICATE` and hard dependence on generated files existing.
