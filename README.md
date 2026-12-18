# N1 ImmortalWrt bypass router

Phicomm N1 (Amlogic S905D) firmware built by GitHub Actions:
ImmortalWrt 24.10 stable ImageBuilder rootfs + ophub amlogic packaging.

- LAN: `10.0.0.253/24`, gateway/DNS `10.0.0.1`, DHCP server off (bypass mode)
- Login: `root` / `password`
- Packages: luci-app-homeproxy + sing-box, cloudflared, msd_lite
- BBR on by default (`fq` + `bbr`)

Trigger the **Build N1 ImmortalWrt** workflow manually; the `.img.gz`
is published to Releases. Write it to USB (balenaEtcher/Rufus, do not
extract), boot from USB first, verify, then install to eMMC from LuCI.
