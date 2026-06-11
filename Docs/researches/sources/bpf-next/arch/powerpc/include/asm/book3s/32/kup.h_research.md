# Research: sources/bpf-next/arch/powerpc/include/asm/book3s/32/kup.h

Source group: `group-000810-e75e84fb258d`
Grouped report: `Docs/researches/groups/group-000810-e75e84fb258d_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/book3s/32/kup.h`
Purpose: Book3S/32 KUAP support using segment-register key bits to gate kernel user access.

Important symbols/configuration: `KUAP_NONE`, `kuap_lock_one`, `kuap_unlock_one`, `uaccess_begin_32s`, `uaccess_end_32s`, save/restore helpers around `current->thread.kuap`, `allow_user_access`, `prevent_user_access`, `__bad_kuap_fault`.

Dependencies: Enabled only with `CONFIG_PPC_KUAP`; uses segment-register MMU (`mtsr/mfsr`, `mfsrin/mtsrin`), `current`, pt_regs, alignment-fixup helpers.

Integration role: Enforces write-side user access restrictions in the 32-bit hash-MMU model by toggling `SR_KS` on selected segments.

Risks: Only write access is tracked here; fault recovery manipulates `regs->kuap` and may emulate unaligned stores across segments. The state is thread-local and must stay synchronized with exception entry/exit paths.

Study notes: This is much more segment/MMU-specific than the 64-bit AMR-based KUAP path.
