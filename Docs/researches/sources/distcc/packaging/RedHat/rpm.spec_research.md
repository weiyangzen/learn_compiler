# Research: sources/distcc/packaging/RedHat/rpm.spec

## Purpose
`rpm.spec` defines how distcc is built, installed, split into client and server RPM packages, and integrated with Red Hat and Debian-like service conventions during package lifecycle events.

## Important APIs/Data Structures
- RPM metadata macros and tags:
  - `%define RELEASE`, `%define rel`, path macros like `%{_bindir}`, `%{_sysconfdir}`, `%{_docdir}`
  - `Name`, `Version`, `Release`, `Source`, `Provides`, `Obsoletes`
- Build/install sections:
  - `%prep`
  - `%build`
  - `%install`
  - `%clean`
  - `%files`
- Subpackage definitions:
  - main package for client tools
  - `%package server` for `distccd`
- Lifecycle scriptlets:
  - `%post server`
  - `%preun server`
  - `%postun server`
- Uses `python_install_record` to capture Python-installed files for inclusion in `%files -f`.

## Control Flow
- `%prep` unpacks the source tarball with `%setup`.
- `%build` runs `./configure` with explicit path macros, disables `sendfile` autodetection for a known 32-bit-on-x86_64 issue, enables RFC2553 support, vendors `popt`, and then invokes `make`, requesting a Python install manifest.
- `%install` installs into `$RPM_BUILD_ROOT`, manually adds logrotate, xinetd, and init-script configuration files, and creates compiler masquerade symlinks under `%{_libdir}/distcc`.
- `%files` for the main package collects client executables, docs, config directories, and Python-installed artifacts. `%files server` collects `distccd` plus server-side configs and manpages.
- `%post server` creates the `distcc` service account, prepares `/var/log/distccd.log`, adds `/etc/services` and `/etc/hosts.allow` entries if missing, registers startup with either `chkconfig` or `update-rc.d`, and attempts to start the daemon.
- `%preun server` removes the `hosts.allow` entry and stops/unregisters the service during uninstall.
- `%postun server` performs Debian-specific purge cleanup for the service account and runlevel entries.

## Dependencies
- Build-time tools and infrastructure include `rpmbuild`, `./configure`, `make`, packaging helper files under `packaging/RedHat/`, and the project’s Python installation logic.
- Runtime integration depends on system tools such as `service`, `chkconfig`, `useradd`, `adduser`, `addgroup`, `update-rc.d`, and optionally `invoke-rc.d`.
- References files outside this spec, including `packaging/RedHat/logrotate.d/distcc`, `xinetd.d/distcc`, `init.d/distcc`, and config files installed by `make install`.

## Integration Points
- Consumed directly by `sources/distcc/packaging/rpm.sh`, which injects `NAME`, `VERSION`, and RPM directory macros before calling `rpmbuild -bb`.
- Produces the RPM layout that downstream deployment tools and system administrators interact with, including service files, documentation, compiler symlink directories, and default configs.
- Bridges distcc’s upstream build system with distro-specific service activation and user-management behavior.

## Risks
- The scriptlets make invasive system changes: creating users/groups, mutating `/etc/services` and `/etc/hosts.allow`, and starting services automatically. Those behaviors can be surprising or incompatible with hardened environments.
- The spec mixes Red Hat and Debian branches in one file, increasing maintenance complexity and the chance that one path silently rots.
- Packaging correctness depends on external helper files and on `python_install_record`; if install output changes, `%files -f python_install_record` can drift.
- The hard-coded workarounds and legacy service assumptions reflect older distros; modern systemd-based environments may need different integration.

## Test/Build Signals
- A successful `rpmbuild -bb` run is the primary build signal and should emit both client and server RPMs.
- Package install/uninstall logs should show whether user creation, service registration, and config file deployment paths executed as intended.
- Failures in `%post`, `%preun`, or `%postun` scriptlets are operational signals that distro assumptions no longer match the host environment.
