Mapping To ENU to PostgresDB

_``import org.hibernate.HibernateException;``_
_``import org.hibernate.engine.spi.SharedSessionContractImplementor;``_

_``import java.sql.PreparedStatement;``_
_``import java.sql.SQLException;``_
_``import java.sql.Types;``_

_``public class PostgreSQLEnumType extends org.hibernate.type.EnumType {``_

    _``public void nullSafeSet(PreparedStatement st, Object value, int index, SharedSessionContractImplementor session)``_
            _``throws HibernateException, SQLException {``_
        _``st.setObject(index, value != null ? ((Enum) value).name() : null, Types.OTHER);``_
    _``}``_
_``}``_creating 