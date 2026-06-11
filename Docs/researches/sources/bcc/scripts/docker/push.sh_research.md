# Research: sources/bcc/scripts/docker/push.sh

Source group: `group-000071-c071ea93fe0d`
Grouped report: `Docs/researches/groups/group-000071-c071ea93fe0d_research.md`

## `sources/bcc/scripts/docker/push.sh`
Coordinates build-and-push tagging logic for Docker images. It builds an image tagged by `${git_sha}-${type_tag}`, pushes it, adds a `${refname}-${type_tag}` tag, and for default release targets may also push unsuffixed branch/tag refs plus `latest`, `edge`, and raw SHA tags on `master`. It depends on [`build.sh`](sources/bcc/scripts/docker/build.sh), registry auth, and GitHub Actions-style `github.ref`/`github.sha` inputs. Risks: undeclared `edge` environment usage, aggressive tag mutation, and branch/tag naming assumptions flowing directly into registry tags.
