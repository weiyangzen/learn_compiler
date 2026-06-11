# Research: sources/bpf-next/arch/powerpc/kernel/secure_boot.c

Source group: `group-000824-bfc53f0098eb`
Grouped report: `Docs/researches/groups/group-000824-bfc53f0098eb_research.md`

## `sources/bpf-next/arch/powerpc/kernel/secure_boot.c`
- Purpose: detects PowerPC secure-boot and trusted-boot enablement from firmware device-tree nodes/properties.
- Important symbols: `get_ppc_fw_sb_node()` matches `ibm,secureboot*`; `is_ppc_secureboot_enabled()` checks `os-secureboot-enforcing` then falls back to root `ibm,secure-boot`; `is_ppc_trustedboot_enabled()` similarly checks `trusted-enabled` or `ibm,trusted-boot`; `arch_get_secureboot()` is the arch hook.
- Dependencies: OF matching and property reads, `str_enabled_disabled()`, and generic secure-boot API hooks.
- Integration role: provides arch-specific policy state to generic kernel secure-boot consumers.
- Risks: emits `pr_info()` on each query, so repeated calls can spam logs; fallback semantics are firmware-contract-specific (`secureboot > 1`, `trustedboot > 0`) and not validated beyond property existence.
- Study notes: the function prefers the firmware security node over the root-node legacy properties, which suggests migration across firmware generations.
