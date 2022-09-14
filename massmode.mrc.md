# MassMode v1.3 (09.08.2015, first release: 13.06.2008)

Enhanced op/voice/kick commands.

Features:
* supports wildcards in nicks
* uses fast kick6 and mode5 tricks (penalty points)
* optimises nick list (does not op already opped nick)

Load to mIRC: `/load -rs massmode.mrc`

Commands:
* `/mv nicklist` - mass voice (+v) [+]
* `/mdv nicklist` - mass devoice (-v)
* `/mh nicklist` - mass half-op (+h) [%]
* `/mdh nicklist` - mass dehalf-op (-h)
* `/mo nicklist` - mass op (+o) [@]
* `/mdo nicklist` - mass deop (-o)
* `/mk nicklist` - mass kick
* `/mkreason reason` - set reason for `/mk` (alias: `/mm`)
