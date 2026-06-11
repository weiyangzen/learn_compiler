# Research: sources/bpf-next/sound/core/vmaster.c

Source group: `group-004212-5d999dc399c4`
Grouped report: `Docs/researches/groups/group-004212-5d999dc399c4_research.md`

## `sources/bpf-next/sound/core/vmaster.c`
Purpose: Virtual master ALSA control implementation that fans a single master value across multiple follower mixer controls.

Important symbols/configuration:
- Data structures: `link_master`, `link_follower`, `link_ctl_info`.
- Public APIs: `_snd_ctl_add_follower`, `snd_ctl_add_followers`, `snd_ctl_make_virtual_master`, `snd_ctl_add_vmaster_hook`, `snd_ctl_sync_vmaster`, `snd_ctl_apply_vmaster_followers`.
- Master callbacks: `master_info/get/put`.
- Follower wrappers: `follower_info/get/put`, `follower_tlv_cmd`, `follower_free`.

Dependencies/integration:
- Built on ALSA control core and TLV metadata.
- Wraps existing `snd_kcontrol` instances by replacing their callbacks while preserving originals in `link_follower.follower`.

Integration role:
- Lets drivers expose one logical master volume/switch over multiple underlying controls without altering follower implementations.

Risks:
- Assumes followers are homogeneous enough for shared master semantics; code does not validate cross-follower compatibility beyond what callbacks return at runtime.
- Integer attenuation logic assumes master max corresponds to 0 dB.
- Follower restoration in `master_free()` copies back saved `snd_kcontrol` state; correctness depends on that snapshot remaining valid.

Study notes:
- `sync_followers()` is the key behavior: read follower with old master, then reapply through follower `put` under the new master.
- Only mono master is modeled even when followers have up to two channels.
