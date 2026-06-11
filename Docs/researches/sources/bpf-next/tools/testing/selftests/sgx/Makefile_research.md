# Research: sources/bpf-next/tools/testing/selftests/sgx/Makefile

Source group: `group-004667-dc6403455824`
Grouped report: `Docs/researches/groups/group-004667-dc6403455824_research.md`

## `sources/bpf-next/tools/testing/selftests/sgx/Makefile`
Purpose: builds the SGX selftest host binary `test_sgx` plus enclave payload `test_encl.elf`, only on x86_64-capable toolchains. Important configuration: `CAN_BUILD_X86_64` gate via `../x86/check_cc.sh`, separate host vs enclave flags, `-static-pie -nostdlib -ffreestanding -fPIE` for enclave code, and linker script use through `test_encl.lds`. Dependencies/integration: links host side with OpenSSL `-lcrypto`, includes kernel tool headers, and embeds assembly objects `call.S` and `sign_key.S`. Risks/study notes: enclave and host build modes are intentionally very different; failures often come from toolchain support, missing OpenSSL, or binutils behavior around freestanding static PIE output.
